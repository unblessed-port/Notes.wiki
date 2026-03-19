```bash
#!/usr/bin/env bash
set -euo pipefail

# Debian client + MikroTik WireGuard bootstrap/add-peer helper
# Based on your original working script, with minimal additions:
# - saved defaults banner
# - default reuse on rerun
# - local peer inventory
# - suggested next client IP
# - confirmation before execution
# - hardened MikroTik public-key retrieval
#
# Password is NOT persisted.

require_cmd() {
  command -v "$1" >/dev/null 2>&1 || {
    echo "Missing required command: $1"
    exit 1
  }
}

require_cmd wg
require_cmd ssh
require_cmd sshpass
require_cmd grep
require_cmd tee
require_cmd tr
require_cmd cut
require_cmd awk
require_cmd wc

WG_DIR="/etc/wireguard"
DEFAULTS_FILE="${WG_DIR}/.mikrotik_wg_defaults"
PEERS_FILE="${WG_DIR}/.mikrotik_wg_peers.csv"

mkdir -p "$WG_DIR"
umask 077

init_state_files() {
  if [[ ! -f "$PEERS_FILE" ]]; then
    echo "peer_name,client_addr,config_file" > "$PEERS_FILE"
    chmod 600 "$PEERS_FILE"
  fi
}

load_defaults() {
  if [[ -f "$DEFAULTS_FILE" ]]; then
    # shellcheck disable=SC1090
    source "$DEFAULTS_FILE"
  fi
}

save_defaults() {
  cat > "$DEFAULTS_FILE" <<EOF
MT_HOST="${MT_HOST}"
MT_USER="${MT_USER}"
WG_IF="${WG_IF}"
WG_PORT="${WG_PORT}"
MT_ENDPOINT="${MT_ENDPOINT}"
SERVER_ADDR="${SERVER_ADDR:-}"
CLIENT_ALLOWED_IPS_DEFAULT="${CLIENT_ALLOWED_IPS}"
CLIENT_DNS_DEFAULT="${CLIENT_DNS}"
CLIENT_KEEPALIVE_DEFAULT="${CLIENT_KEEPALIVE}"
EOF
  chmod 600 "$DEFAULTS_FILE"
}

record_peer() {
  printf '%s,%s,%s\n' "$PEER_NAME" "$CLIENT_ADDR" "${WG_DIR}/${PEER_NAME}.conf" >> "$PEERS_FILE"
}

show_banner() {
  if [[ -f "$DEFAULTS_FILE" ]]; then
    echo
    echo "========================================"
    echo "Saved MikroTik WireGuard defaults"
    echo "========================================"
    echo "MikroTik host      : ${MT_HOST:-}"
    echo "MikroTik user      : ${MT_USER:-}"
    echo "WG interface       : ${WG_IF:-}"
    echo "WG port            : ${WG_PORT:-}"
    echo "Endpoint           : ${MT_ENDPOINT:-}"
    echo "Server tunnel CIDR : ${SERVER_ADDR:-}"
    echo "Default AllowedIPs : ${CLIENT_ALLOWED_IPS_DEFAULT:-}"
    echo "Default DNS        : ${CLIENT_DNS_DEFAULT:-}"
    echo "Default Keepalive  : ${CLIENT_KEEPALIVE_DEFAULT:-}"
    echo "========================================"
  fi
}

confirm() {
  local prompt="$1"
  local ans
  read -r -p "$prompt (type yes or no): " ans
  [[ "$ans" == "yes" ]]
}

prompt_required() {
  local prompt="$1"
  local value
  while true; do
    read -r -p "$prompt (required, do not leave blank): " value
    if [[ -n "$value" ]]; then
      printf '%s\n' "$value"
      return 0
    fi
    echo "This value is required."
  done
}

prompt_default() {
  local prompt="$1"
  local default="${2:-}"
  local blank_behavior="${3:-}"
  local value

  if [[ -n "$default" ]]; then
    read -r -p "$prompt (leave blank to use: $default): " value
    printf '%s\n' "${value:-$default}"
  elif [[ -n "$blank_behavior" ]]; then
    read -r -p "$prompt (leave blank to ${blank_behavior}): " value
    printf '%s\n' "$value"
  else
    read -r -p "$prompt: " value
    printf '%s\n' "$value"
  fi
}

is_ipv4() {
  local ip="$1"
  [[ "$ip" =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]] || return 1

  local IFS=.
  local o1 o2 o3 o4
  read -r o1 o2 o3 o4 <<< "$ip"

  for octet in "$o1" "$o2" "$o3" "$o4"; do
    [[ "$octet" =~ ^[0-9]+$ ]] || return 1
    (( octet >= 0 && octet <= 255 )) || return 1
  done
}

is_cidr() {
  local cidr="$1"
  [[ "$cidr" == */* ]] || return 1

  local ip="${cidr%/*}"
  local mask="${cidr#*/}"

  is_ipv4 "$ip" || return 1
  [[ "$mask" =~ ^[0-9]+$ ]] || return 1
  (( mask >= 0 && mask <= 32 )) || return 1
}

ip_to_int() {
  local ip="$1"
  is_ipv4 "$ip" || {
    echo "Invalid IPv4 address passed to ip_to_int: $ip" >&2
    return 1
  }

  local IFS=.
  local a b c d
  read -r a b c d <<< "$ip"
  echo $(( (a << 24) + (b << 16) + (c << 8) + d ))
}

int_to_ip() {
  local ip_int="$1"
  local a b c d
  a=$(( (ip_int >> 24) & 255 ))
  b=$(( (ip_int >> 16) & 255 ))
  c=$(( (ip_int >> 8) & 255 ))
  d=$(( ip_int & 255 ))
  echo "${a}.${b}.${c}.${d}"
}

increment_cidr_ip() {
  local cidr="$1"
  is_cidr "$cidr" || {
    echo "Invalid CIDR passed to increment_cidr_ip: $cidr" >&2
    return 1
  }

  local ip="${cidr%/*}"
  local mask="${cidr#*/}"
  local next_int
  next_int=$(( $(ip_to_int "$ip") + 1 ))
  echo "$(int_to_ip "$next_int")/${mask}"
}

show_local_peers() {
  init_state_files
  echo
  echo "Existing locally recorded peers:"

  local found=0
  while IFS=',' read -r peer_name client_addr config_file; do
    [[ "${peer_name:-}" == "peer_name" ]] && continue
    [[ -z "${peer_name:-}" ]] && continue
    is_cidr "${client_addr:-}" || continue

    printf '  - %-20s %-18s %s\n' "$peer_name" "$client_addr" "$config_file"
    found=1
  done < "$PEERS_FILE"

  if [[ $found -eq 0 ]]; then
    echo "  (none)"
  fi

  return 0
}

suggest_next_client_addr() {
  init_state_files

  local last_valid_addr=""
  while IFS=',' read -r peer_name client_addr config_file; do
    [[ "${peer_name:-}" == "peer_name" ]] && continue
    is_cidr "${client_addr:-}" || continue
    last_valid_addr="$client_addr"
  done < "$PEERS_FILE"

  if [[ -n "$last_valid_addr" ]]; then
    increment_cidr_ip "$last_valid_addr"
    return
  fi

  if [[ -n "${SERVER_ADDR:-}" ]]; then
    local base_ip
    base_ip="${SERVER_ADDR%/*}"
    if is_ipv4 "$base_ip"; then
      echo "$(int_to_ip $(( $(ip_to_int "$base_ip") + 1 )))/32"
      return
    fi
  fi

  echo "10.10.50.2/32"
}

ask_common() {
  load_defaults
  show_banner
  show_local_peers
  echo

  if [[ -n "${MT_HOST:-}" ]]; then
    MT_HOST="$(prompt_default "MikroTik management IP or hostname" "${MT_HOST}")"
  else
    MT_HOST="$(prompt_required "MikroTik management IP or hostname")"
  fi

  if [[ -n "${MT_USER:-}" ]]; then
    MT_USER="$(prompt_default "MikroTik SSH username" "${MT_USER}")"
  else
    MT_USER="$(prompt_required "MikroTik SSH username")"
  fi

  MT_PASS="$(prompt_required "MikroTik SSH password")"

  WG_IF="$(prompt_default "WireGuard interface name on MikroTik (example: wg0)" "${WG_IF:-wireguard1}")"
  WG_PORT="$(prompt_default "WireGuard listen port on MikroTik (example: 51820)" "${WG_PORT:-51820}")"
  PEER_NAME="$(prompt_required "Client peer name (example: laptop01)")"

  local suggested_addr
  suggested_addr="$(suggest_next_client_addr)"
  echo
  echo "Suggested next client tunnel address/CIDR: ${suggested_addr}"
  if confirm "Use suggested address ${suggested_addr}"; then
    CLIENT_ADDR="$suggested_addr"
  else
    CLIENT_ADDR="$(prompt_default "Client tunnel address/CIDR (example: 10.10.50.2/32)" "${suggested_addr}")"
  fi

  CLIENT_ALLOWED_IPS="$(prompt_default \
    "Client AllowedIPs (example: 0.0.0.0/0 or 10.10.50.0/24,192.168.88.0/24)" \
    "${CLIENT_ALLOWED_IPS_DEFAULT:-0.0.0.0/0}")"

  CLIENT_DNS="$(prompt_default \
    "Client DNS server" \
    "${CLIENT_DNS_DEFAULT:-}" \
    "leave it empty / skip DNS")"

  MT_ENDPOINT="$(prompt_default \
    "MikroTik public endpoint for client config (IP or FQDN)" \
    "${MT_ENDPOINT:-$MT_HOST}")"

  CLIENT_KEEPALIVE="$(prompt_default \
    "PersistentKeepalive for client (example: 25)" \
    "${CLIENT_KEEPALIVE_DEFAULT:-25}" \
    "leave it empty / omit it from the config")"

  echo
  echo "Planned values:"
  echo "  MikroTik host : ${MT_HOST}"
  echo "  MikroTik user : ${MT_USER}"
  echo "  MikroTik pass : ${MT_PASS}"
  echo "  WG interface  : ${WG_IF}"
  echo "  WG port       : ${WG_PORT}"
  echo "  Peer name     : ${PEER_NAME}"
  echo "  Client addr   : ${CLIENT_ADDR}"
  echo "  AllowedIPs    : ${CLIENT_ALLOWED_IPS}"
  echo "  DNS           : ${CLIENT_DNS:-<empty / omitted>}"
  echo "  Endpoint      : ${MT_ENDPOINT}:${WG_PORT}"
  echo "  Keepalive     : ${CLIENT_KEEPALIVE:-<empty / omitted>}"
  echo

  confirm "Proceed with these values" || {
    echo "Aborted."
    exit 1
  }
}

ask_bootstrap_only() {
  SERVER_ADDR="$(prompt_default \
    "Server tunnel address/CIDR for MikroTik interface (example: 10.10.50.1/24)" \
    "${SERVER_ADDR:-10.10.50.1/24}")"

  read -r -p "Add MikroTik firewall INPUT allow rule for UDP port ${WG_PORT}? (type yes or no): " ADD_FW_PORT
  read -r -p "Allow MikroTik services from WG subnet in INPUT chain? (type yes or no): " ADD_FW_SUBNET

  if [[ "${ADD_FW_SUBNET}" == "yes" ]]; then
    WG_SUBNET="$(prompt_required "WG subnet/CIDR to allow to router services (example: 10.10.50.0/24)")"
  fi

  echo
  echo "Bootstrap-specific values:"
  echo "  Server tunnel CIDR : ${SERVER_ADDR}"
  echo "  Add UDP INPUT rule : ${ADD_FW_PORT}"
  echo "  Allow WG subnet    : ${ADD_FW_SUBNET}"
  if [[ "${ADD_FW_SUBNET}" == "yes" ]]; then
    echo "  WG subnet/CIDR     : ${WG_SUBNET}"
  fi
  echo

  confirm "Proceed with these bootstrap-specific values" || {
    echo "Aborted."
    exit 1
  }
}

build_client_keys() {
  local priv_file="${WG_DIR}/${PEER_NAME}_private.key"
  local pub_file="${WG_DIR}/${PEER_NAME}_public.key"

  if [[ -f "$priv_file" || -f "$pub_file" ]]; then
    echo
    read -r -p "Key files already exist for ${PEER_NAME}. Overwrite? (type yes or no): " OVERWRITE_KEYS
    [[ "$OVERWRITE_KEYS" == "yes" ]] || {
      echo "Refusing to overwrite existing key files."
      exit 1
    }
  fi

  wg genkey | tee "$priv_file" | wg pubkey | tee "$pub_file" >/dev/null
  chmod 600 "$priv_file" "$pub_file"

  CLIENT_PRIVATE_KEY="$(cat "$priv_file")"
  CLIENT_PUBLIC_KEY="$(cat "$pub_file")"
}

ssh_mt() {
  sshpass -p "$MT_PASS" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$1"
}

mikrotik_create_interface() {
  echo
  echo "[*] Creating WireGuard interface on MikroTik..."
  ssh_mt "/interface/wireguard/add name=\"${WG_IF}\" listen-port=${WG_PORT}"

  echo "[*] Assigning server tunnel IP to MikroTik WG interface..."
  ssh_mt "/ip/address/add address=${SERVER_ADDR} interface=\"${WG_IF}\""

  if [[ "${ADD_FW_PORT}" == "yes" ]]; then
    echo "[*] Adding MikroTik firewall INPUT rule for UDP ${WG_PORT}..."
    ssh_mt "/ip/firewall/filter/add action=accept chain=input protocol=udp dst-port=${WG_PORT} comment=\"allow-${WG_IF}-udp\""
  fi

  if [[ "${ADD_FW_SUBNET}" == "yes" ]]; then
    echo "[*] Allowing WG subnet to access MikroTik services..."
    ssh_mt "/ip/firewall/filter/add action=accept chain=input src-address=${WG_SUBNET} comment=\"allow-${WG_IF}-subnet-input\""
  fi
}

mikrotik_get_public_key() {
  echo
  echo "[*] Retrieving MikroTik WireGuard public key..."
  local output
  local grep_output

  if ! output="$(ssh_mt "/interface/wireguard/print detail without-paging where name=\"${WG_IF}\"" 2>&1)"; then
    echo "Failed to retrieve MikroTik WireGuard interface details."
    echo "Raw output was:"
    printf '%s\n' "$output"
    exit 1
  fi

  grep_output="$(printf '%s\n' "$output" | tr -d '\r' | grep -o 'public-key=\"[^\"]*\"' || true)"
  SERVER_PUBLIC_KEY="$(printf '%s\n' "$grep_output" | head -n1 | cut -d'"' -f2)"

  if [[ -z "${SERVER_PUBLIC_KEY:-}" ]]; then
    echo "Failed to extract MikroTik public key."
    echo "Raw output was:"
    printf '%s\n' "$output"
    exit 1
  fi
}

mikrotik_add_peer() {
  echo
  echo "[*] Adding Debian client public key as MikroTik peer..."
  ssh_mt "/interface/wireguard/peers/add interface=\"${WG_IF}\" public-key=\"${CLIENT_PUBLIC_KEY}\" allowed-address=${CLIENT_ADDR} comment=\"${PEER_NAME}\""
}

build_client_config() {
  local conf_file="${WG_DIR}/${PEER_NAME}.conf"

  {
    echo "[Interface]"
    echo "PrivateKey = ${CLIENT_PRIVATE_KEY}"
    echo "Address = ${CLIENT_ADDR}"
    [[ -n "${CLIENT_DNS}" ]] && echo "DNS = ${CLIENT_DNS}"
    echo
    echo "[Peer]"
    echo "PublicKey = ${SERVER_PUBLIC_KEY}"
    echo "AllowedIPs = ${CLIENT_ALLOWED_IPS}"
    echo "Endpoint = ${MT_ENDPOINT}:${WG_PORT}"
    [[ -n "${CLIENT_KEEPALIVE}" ]] && echo "PersistentKeepalive = ${CLIENT_KEEPALIVE}"
  } | tee "$conf_file" >/dev/null

  chmod 600 "$conf_file"

  echo
  echo "[*] Client config written to: ${conf_file}"
  echo "[*] Client private key: ${WG_DIR}/${PEER_NAME}_private.key"
  echo "[*] Client public key:  ${WG_DIR}/${PEER_NAME}_public.key"
}

main_menu() {
  init_state_files

  echo "Select mode:"
  echo "1) Bootstrap MikroTik WG interface and create first client"
  echo "2) Add another client to existing MikroTik WG interface"
  read -r -p "Choice (enter 1 or 2): " MODE

  case "$MODE" in
    1)
      ask_common
      ask_bootstrap_only
      build_client_keys
      mikrotik_create_interface
      mikrotik_get_public_key
      mikrotik_add_peer
      build_client_config
      save_defaults
      record_peer
      ;;
    2)
      ask_common
      build_client_keys
      mikrotik_get_public_key
      mikrotik_add_peer
      build_client_config
      save_defaults
      record_peer
      ;;
    *)
      echo "Invalid choice."
      exit 1
      ;;
  esac
}

main_menu
```