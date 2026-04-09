```bash
#!/usr/bin/env bash
set -euo pipefail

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
require_cmd head

WG_DIR="/etc/wireguard"
mkdir -p "$WG_DIR"
umask 077

MT_HOST=""
MT_USER=""
MT_PASS=""

prompt_required() {
  local prompt="$1"
  local value=""
  while [[ -z "$value" ]]; do
    read -r -p "$prompt: " value
  done
  printf '%s\n' "$value"
}

prompt_default() {
  local prompt="$1"
  local default="$2"
  local value=""
  read -r -p "$prompt [press Enter for ${default}]: " value
  printf '%s\n' "${value:-$default}"
}

confirm() {
  local ans=""
  read -r -p "$1 (yes/no): " ans
  [[ "$ans" == "yes" ]]
}

get_mt_creds_if_missing() {
  [[ -n "$MT_HOST" ]] || MT_HOST="$(prompt_required "MikroTik management IP or hostname")"
  [[ -n "$MT_USER" ]] || MT_USER="$(prompt_required "MikroTik SSH username")"
  [[ -n "$MT_PASS" ]] || MT_PASS="$(prompt_required "MikroTik SSH password")"
}

ssh_mt() {
  sshpass -p "$MT_PASS" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$1"
}

build_client_keys() {
  PRIV_FILE="${WG_DIR}/${PEER_NAME}_private.key"
  PUB_FILE="${WG_DIR}/${PEER_NAME}_public.key"

  if [[ -f "$PRIV_FILE" || -f "$PUB_FILE" ]]; then
    confirm "Key files already exist for ${PEER_NAME}. Overwrite them" || return 1
  fi

  wg genkey | tee "$PRIV_FILE" | wg pubkey | tee "$PUB_FILE" >/dev/null
  chmod 600 "$PRIV_FILE" "$PUB_FILE"

  CLIENT_PRIVATE_KEY="$(cat "$PRIV_FILE")"
  CLIENT_PUBLIC_KEY="$(cat "$PUB_FILE")"
}

mikrotik_get_public_key() {
  SERVER_PUBLIC_KEY="$(
    ssh_mt "/interface/wireguard/print detail without-paging where name=\"${WG_IF}\"" \
    | tr -d '\r' \
    | grep -o 'public-key=\"[^\"]*\"' \
    | head -n1 \
    | cut -d'"' -f2
  )"
}

build_client_config() {
  CONF_FILE="${WG_DIR}/${PEER_NAME}.conf"

  {
    echo "[Interface]"
    echo "PrivateKey = ${CLIENT_PRIVATE_KEY}"
    echo "Address = ${CLIENT_ADDR}"
    [[ -n "$CLIENT_DNS" ]] && echo "DNS = ${CLIENT_DNS}"
    echo
    echo "[Peer]"
    echo "PublicKey = ${SERVER_PUBLIC_KEY}"
    echo "AllowedIPs = ${CLIENT_ALLOWED_IPS}"
    echo "Endpoint = ${MT_ENDPOINT}:${WG_PORT}"
    [[ -n "$CLIENT_KEEPALIVE" ]] && echo "PersistentKeepalive = ${CLIENT_KEEPALIVE}"
  } > "$CONF_FILE"

  chmod 600 "$CONF_FILE"

  echo
  echo "Client config written to: $CONF_FILE"
  echo "Client private key file : $PRIV_FILE"
  echo "Client public key file  : $PUB_FILE"
}

ask_common() {
  get_mt_creds_if_missing

  WG_IF="$(prompt_default "WireGuard interface name on MikroTik" "${WG_IF:-wireguard1}")"
  WG_PORT="$(prompt_default "WireGuard listen port on MikroTik" "${WG_PORT:-51820}")"
  PEER_NAME="$(prompt_required "Client peer name")"
  CLIENT_ADDR="$(prompt_default "Client tunnel address/CIDR" "${CLIENT_ADDR:-10.10.50.2/32}")"
  CLIENT_ALLOWED_IPS="$(prompt_default "Client AllowedIPs" "${CLIENT_ALLOWED_IPS:-0.0.0.0/0}")"

  read -r -p "Client DNS server [press Enter to omit]: " CLIENT_DNS
  MT_ENDPOINT="$(prompt_default "MikroTik public endpoint for client config" "${MT_ENDPOINT:-$MT_HOST}")"
  read -r -p "PersistentKeepalive [press Enter for 25, or type 0/blank to control manually]: " CLIENT_KEEPALIVE
  CLIENT_KEEPALIVE="${CLIENT_KEEPALIVE:-25}"
}

option1() {
  ask_common
  SERVER_ADDR="$(prompt_default "Server tunnel address/CIDR for MikroTik interface" "${SERVER_ADDR:-10.10.50.1/24}")"

  echo
  echo "Planned config:"
  echo "  MikroTik host      : $MT_HOST"
  echo "  MikroTik user      : $MT_USER"
  echo "  MikroTik pass      : $MT_PASS"
  echo "  WG interface       : $WG_IF"
  echo "  WG port            : $WG_PORT"
  echo "  Server tunnel CIDR : $SERVER_ADDR"
  echo "  Peer name          : $PEER_NAME"
  echo "  Client addr        : $CLIENT_ADDR"
  echo "  AllowedIPs         : $CLIENT_ALLOWED_IPS"
  echo "  DNS                : ${CLIENT_DNS:-<omitted>}"
  echo "  Endpoint           : ${MT_ENDPOINT}:${WG_PORT}"
  echo "  Keepalive          : ${CLIENT_KEEPALIVE:-<omitted>}"
  echo

  confirm "Proceed" || return 0

  build_client_keys
  ssh_mt "/interface/wireguard/add name=\"${WG_IF}\" listen-port=${WG_PORT}"
  ssh_mt "/ip/address/add address=${SERVER_ADDR} interface=\"${WG_IF}\""
  mikrotik_get_public_key
  ssh_mt "/interface/wireguard/peers/add interface=\"${WG_IF}\" public-key=\"${CLIENT_PUBLIC_KEY}\" allowed-address=${CLIENT_ADDR} comment=\"${PEER_NAME}\""
  build_client_config

  echo
  echo "Bootstrap complete."
}

option2() {
  ask_common

  echo
  echo "Planned config:"
  echo "  MikroTik host : $MT_HOST"
  echo "  MikroTik user : $MT_USER"
  echo "  MikroTik pass : $MT_PASS"
  echo "  WG interface  : $WG_IF"
  echo "  WG port       : $WG_PORT"
  echo "  Peer name     : $PEER_NAME"
  echo "  Client addr   : $CLIENT_ADDR"
  echo "  AllowedIPs    : $CLIENT_ALLOWED_IPS"
  echo "  DNS           : ${CLIENT_DNS:-<omitted>}"
  echo "  Endpoint      : ${MT_ENDPOINT}:${WG_PORT}"
  echo "  Keepalive     : ${CLIENT_KEEPALIVE:-<omitted>}"
  echo

  confirm "Proceed" || return 0

  build_client_keys
  mikrotik_get_public_key
  ssh_mt "/interface/wireguard/peers/add interface=\"${WG_IF}\" public-key=\"${CLIENT_PUBLIC_KEY}\" allowed-address=${CLIENT_ADDR} comment=\"${PEER_NAME}\""
  build_client_config

  echo
  echo "Client added."
}

option3() {
  get_mt_creds_if_missing
  FIREWALL_CMD="$(prompt_required "Enter the full MikroTik firewall command to run")"

  echo
  echo "About to run on MikroTik:"
  echo "  Host    : $MT_HOST"
  echo "  User    : $MT_USER"
  echo "  Pass    : $MT_PASS"
  echo "  Command : $FIREWALL_CMD"
  echo

  confirm "Proceed" || return 0
  ssh_mt "$FIREWALL_CMD"

  echo
  echo "Command executed."
}

main_menu() {
  local choice=""

  while true; do
    echo
    echo "Select mode:"
    echo "1) Bootstrap MikroTik WG interface and create first client"
    echo "2) Add another client to existing MikroTik WG interface"
    echo "3) Run a MikroTik firewall command"
    echo "4) Quit"
    read -r -p "Choice: " choice

    case "$choice" in
      1) option1 ;;
      2) option2 ;;
      3) option3 ;;
      4) break ;;
      *) echo "Invalid choice." ;;
    esac
  done
}

main_menu
```

# With colors AND spacing ooo

```bash
#!/usr/bin/env bash
set -euo pipefail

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
require_cmd head

WG_DIR="/etc/wireguard"
mkdir -p "$WG_DIR"
umask 077

MT_HOST=""
MT_USER=""
MT_PASS=""

C_RESET=$'\033[0m'
C_RED=$'\033[1;31m'
C_GREEN=$'\033[1;32m'
C_YELLOW=$'\033[1;33m'
C_BLUE=$'\033[1;34m'
C_CYAN=$'\033[1;36m'
C_WHITE=$'\033[1;37m'

sep() {
  echo
  printf '%*s\n' 72 '' | tr ' ' '='
  echo
}

subsep() {
  echo
  printf '%*s\n' 72 '' | tr ' ' '-'
  echo
}

prompt_required() {
  local prompt="$1"
  local value=""
  while [[ -z "$value" ]]; do
    read -r -p "${C_CYAN}${prompt}:${C_RESET} " value
  done
  printf '%s\n' "$value"
}

prompt_default() {
  local prompt="$1"
  local default="$2"
  local value=""
  read -r -p "${C_CYAN}${prompt} [press Enter for ${default}]:${C_RESET} " value
  printf '%s\n' "${value:-$default}"
}

confirm() {
  local ans=""
  read -r -p "${C_YELLOW}$1 (yes/no):${C_RESET} " ans
  [[ "$ans" == "yes" ]]
}

get_mt_creds_if_missing() {
  [[ -n "$MT_HOST" ]] || MT_HOST="$(prompt_required "MikroTik management IP or hostname")"
  [[ -n "$MT_USER" ]] || MT_USER="$(prompt_required "MikroTik SSH username")"
  [[ -n "$MT_PASS" ]] || MT_PASS="$(prompt_required "MikroTik SSH password")"
}

ssh_mt() {
  sshpass -p "$MT_PASS" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$1"
}

build_client_keys() {
  PRIV_FILE="${WG_DIR}/${PEER_NAME}_private.key"
  PUB_FILE="${WG_DIR}/${PEER_NAME}_public.key"

  if [[ -f "$PRIV_FILE" || -f "$PUB_FILE" ]]; then
    confirm "Key files already exist for ${PEER_NAME}. Overwrite them" || return 1
  fi

  wg genkey | tee "$PRIV_FILE" | wg pubkey | tee "$PUB_FILE" >/dev/null
  chmod 600 "$PRIV_FILE" "$PUB_FILE"

  CLIENT_PRIVATE_KEY="$(cat "$PRIV_FILE")"
  CLIENT_PUBLIC_KEY="$(cat "$PUB_FILE")"
}

mikrotik_get_public_key() {
  SERVER_PUBLIC_KEY="$(
    ssh_mt "/interface/wireguard/print detail without-paging where name=\"${WG_IF}\"" \
    | tr -d '\r' \
    | grep -o 'public-key=\"[^\"]*\"' \
    | head -n1 \
    | cut -d'"' -f2
  )"
}

build_client_config() {
  CONF_FILE="${WG_DIR}/${PEER_NAME}.conf"

  {
    echo "[Interface]"
    echo "PrivateKey = ${CLIENT_PRIVATE_KEY}"
    echo "Address = ${CLIENT_ADDR}"
    [[ -n "$CLIENT_DNS" ]] && echo "DNS = ${CLIENT_DNS}"
    echo
    echo "[Peer]"
    echo "PublicKey = ${SERVER_PUBLIC_KEY}"
    echo "AllowedIPs = ${CLIENT_ALLOWED_IPS}"
    echo "Endpoint = ${MT_ENDPOINT}:${WG_PORT}"
    [[ -n "$CLIENT_KEEPALIVE" ]] && echo "PersistentKeepalive = ${CLIENT_KEEPALIVE}"
  } > "$CONF_FILE"

  chmod 600 "$CONF_FILE"

  subsep
  echo "${C_GREEN}Client config written to:${C_RESET} $CONF_FILE"
  echo
  echo "${C_GREEN}Client private key file :${C_RESET} $PRIV_FILE"
  echo "${C_GREEN}Client public key file  :${C_RESET} $PUB_FILE"
  subsep
}

ask_common() {
  get_mt_creds_if_missing

  sep
  echo "${C_BLUE}COMMON WIREGUARD CLIENT VALUES${C_RESET}"
  subsep

  WG_IF="$(prompt_default "WireGuard interface name on MikroTik" "${WG_IF:-wireguard1}")"
  WG_PORT="$(prompt_default "WireGuard listen port on MikroTik" "${WG_PORT:-51820}")"
  PEER_NAME="$(prompt_required "Client peer name")"
  CLIENT_ADDR="$(prompt_default "Client tunnel address/CIDR" "${CLIENT_ADDR:-10.10.50.2/32}")"
  CLIENT_ALLOWED_IPS="$(prompt_default "Client AllowedIPs" "${CLIENT_ALLOWED_IPS:-0.0.0.0/0}")"

  read -r -p "${C_CYAN}Client DNS server [press Enter to omit]:${C_RESET} " CLIENT_DNS
  MT_ENDPOINT="$(prompt_default "MikroTik public endpoint for client config" "${MT_ENDPOINT:-$MT_HOST}")"
  read -r -p "${C_CYAN}PersistentKeepalive [press Enter for 25, or type 0/blank to control manually]:${C_RESET} " CLIENT_KEEPALIVE
  CLIENT_KEEPALIVE="${CLIENT_KEEPALIVE:-25}"
}

option1() {
  sep
  echo "${C_BLUE}BOOTSTRAP WG + FIRST CLIENT${C_RESET}"
  sep

  ask_common
  SERVER_ADDR="$(prompt_default "Server tunnel address/CIDR for MikroTik interface" "${SERVER_ADDR:-10.10.50.1/24}")"

  sep
  echo "${C_WHITE}PLANNED CONFIG${C_RESET}"
  echo
  echo "  ${C_CYAN}MikroTik host${C_RESET}      : $MT_HOST"
  echo "  ${C_CYAN}MikroTik user${C_RESET}      : $MT_USER"
  echo "  ${C_CYAN}MikroTik pass${C_RESET}      : $MT_PASS"
  echo
  echo "  ${C_CYAN}WG interface${C_RESET}       : $WG_IF"
  echo "  ${C_CYAN}WG port${C_RESET}            : $WG_PORT"
  echo "  ${C_CYAN}Server tunnel CIDR${C_RESET} : $SERVER_ADDR"
  echo
  echo "  ${C_CYAN}Peer name${C_RESET}          : $PEER_NAME"
  echo "  ${C_CYAN}Client addr${C_RESET}        : $CLIENT_ADDR"
  echo "  ${C_CYAN}AllowedIPs${C_RESET}         : $CLIENT_ALLOWED_IPS"
  echo "  ${C_CYAN}DNS${C_RESET}                : ${CLIENT_DNS:-<omitted>}"
  echo "  ${C_CYAN}Endpoint${C_RESET}           : ${MT_ENDPOINT}:${WG_PORT}"
  echo "  ${C_CYAN}Keepalive${C_RESET}          : ${CLIENT_KEEPALIVE:-<omitted>}"
  sep

  confirm "Proceed" || return 0

  echo "${C_YELLOW}Creating client keys...${C_RESET}"
  echo
  build_client_keys

  echo "${C_YELLOW}Creating WireGuard interface on MikroTik...${C_RESET}"
  echo
  ssh_mt "/interface/wireguard/add name=\"${WG_IF}\" listen-port=${WG_PORT}"

  echo
  echo "${C_YELLOW}Assigning tunnel address on MikroTik...${C_RESET}"
  echo
  ssh_mt "/ip/address/add address=${SERVER_ADDR} interface=\"${WG_IF}\""

  echo
  echo "${C_YELLOW}Retrieving MikroTik public key...${C_RESET}"
  echo
  mikrotik_get_public_key

  echo
  echo "${C_YELLOW}Adding client as MikroTik peer...${C_RESET}"
  echo
  ssh_mt "/interface/wireguard/peers/add interface=\"${WG_IF}\" public-key=\"${CLIENT_PUBLIC_KEY}\" allowed-address=${CLIENT_ADDR} comment=\"${PEER_NAME}\""

  build_client_config

  sep
  echo "${C_GREEN}BOOTSTRAP COMPLETE${C_RESET}"
  sep
}

option2() {
  sep
  echo "${C_BLUE}ADD CLIENT${C_RESET}"
  sep

  ask_common

  sep
  echo "${C_WHITE}PLANNED CONFIG${C_RESET}"
  echo
  echo "  ${C_CYAN}MikroTik host${C_RESET} : $MT_HOST"
  echo "  ${C_CYAN}MikroTik user${C_RESET} : $MT_USER"
  echo "  ${C_CYAN}MikroTik pass${C_RESET} : $MT_PASS"
  echo
  echo "  ${C_CYAN}WG interface${C_RESET}  : $WG_IF"
  echo "  ${C_CYAN}WG port${C_RESET}       : $WG_PORT"
  echo
  echo "  ${C_CYAN}Peer name${C_RESET}     : $PEER_NAME"
  echo "  ${C_CYAN}Client addr${C_RESET}   : $CLIENT_ADDR"
  echo "  ${C_CYAN}AllowedIPs${C_RESET}    : $CLIENT_ALLOWED_IPS"
  echo "  ${C_CYAN}DNS${C_RESET}           : ${CLIENT_DNS:-<omitted>}"
  echo "  ${C_CYAN}Endpoint${C_RESET}      : ${MT_ENDPOINT}:${WG_PORT}"
  echo "  ${C_CYAN}Keepalive${C_RESET}     : ${CLIENT_KEEPALIVE:-<omitted>}"
  sep

  confirm "Proceed" || return 0

  echo "${C_YELLOW}Creating client keys...${C_RESET}"
  echo
  build_client_keys

  echo
  echo "${C_YELLOW}Retrieving MikroTik public key...${C_RESET}"
  echo
  mikrotik_get_public_key

  echo
  echo "${C_YELLOW}Adding client as MikroTik peer...${C_RESET}"
  echo
  ssh_mt "/interface/wireguard/peers/add interface=\"${WG_IF}\" public-key=\"${CLIENT_PUBLIC_KEY}\" allowed-address=${CLIENT_ADDR} comment=\"${PEER_NAME}\""

  build_client_config

  sep
  echo "${C_GREEN}CLIENT ADDED${C_RESET}"
  sep
}

option3() {
  sep
  echo "${C_BLUE}RUN MIKROTIK FIREWALL COMMAND${C_RESET}"
  sep

  get_mt_creds_if_missing
  FIREWALL_CMD="$(prompt_required "Enter the full MikroTik firewall command to run")"

  sep
  echo "${C_WHITE}ABOUT TO RUN ON MIKROTIK${C_RESET}"
  echo
  echo "  ${C_CYAN}Host${C_RESET}    : $MT_HOST"
  echo "  ${C_CYAN}User${C_RESET}    : $MT_USER"
  echo "  ${C_CYAN}Pass${C_RESET}    : $MT_PASS"
  echo
  echo "  ${C_CYAN}Command${C_RESET} : $FIREWALL_CMD"
  sep

  confirm "Proceed" || return 0

  echo "${C_YELLOW}Executing MikroTik command...${C_RESET}"
  echo
  ssh_mt "$FIREWALL_CMD"

  sep
  echo "${C_GREEN}COMMAND EXECUTED${C_RESET}"
  sep
}

main_menu() {
  local choice=""

  while true; do
    sep
    echo "${C_BLUE}MAIN MENU${C_RESET}"
    echo
    echo "${C_WHITE}1)${C_RESET} Bootstrap MikroTik WG interface and create first client"
    echo
    echo "${C_WHITE}2)${C_RESET} Add another client to existing MikroTik WG interface"
    echo
    echo "${C_WHITE}3)${C_RESET} Run a MikroTik firewall command"
    echo
    echo "${C_WHITE}4)${C_RESET} Quit"
    echo
    read -r -p "${C_CYAN}Choice:${C_RESET} " choice
    echo

    case "$choice" in
      1) option1 ;;
      2) option2 ;;
      3) option3 ;;
      4)
        sep
        echo "${C_RED}EXITING${C_RESET}"
        sep
        break
        ;;
      *)
        echo "${C_RED}Invalid choice.${C_RESET}"
        ;;
    esac
  done
}

main_menu
```

```bash
option2() {
  local base_net=""
  local tmp_file=""
  local target=""
  local routeros_output=""
  local -a live_targets=()

  echo
  echo "Enumeration"
  echo

  base_net="$(prompt_default "Base network for ping sweep (first three octets only)" "192.168.100")"
  tmp_file="$(mktemp)"

  echo
  echo "Running ping sweep on ${base_net}.1-254 ..."
  echo

  for i in {1..254}; do
    (
      if ping -c 1 -W 1 "${base_net}.${i}" 2>/dev/null | grep -q 'bytes from'; then
        echo "${base_net}.${i}" >> "$tmp_file"
      fi
    ) &
  done

  wait

  if [[ -s "$tmp_file" ]]; then
    mapfile -t live_targets < <(sort -V "$tmp_file")
  fi

  rm -f "$tmp_file"

  echo
  echo "Targets found:"
  if [[ ${#live_targets[@]} -eq 0 ]]; then
    echo "No live targets found."
    return 0
  fi

  for target in "${live_targets[@]}"; do
    echo "- $target"
  done

  echo
  echo "Running nmap against found targets ..."
  echo
  nmap -p 22,80,8291 --open "${live_targets[@]}" || true

  for target in "${live_targets[@]}"; do
    echo
    echo "Target: $target"
    echo

    echo "Checking HTTP response for RouterOS ..."
    routeros_output="$(curl -s "http://${target}" | grep 'RouterOS' || true)"
    if [[ -n "$routeros_output" ]]; then
      echo "$routeros_output"
    else
      echo "No RouterOS string found."
    fi

    echo
    echo "Running traceroute ..."
    traceroute "$target" || true
  done
}

option5() {
  local binary_path=""
  local target_ip=""
  local extra_args=""

  echo
  echo "Run binaries"
  echo

  binary_path="$(prompt_required "Binary or script path")"
  target_ip="$(prompt_required "Target IP")"
  read -r -p "Extra arguments [press Enter to leave blank]: " extra_args

  echo
  echo "Skeleton only. Nothing runs yet."
  echo
  echo "Binary: $binary_path"
  echo "Target: $target_ip"
  echo "Extra args: ${extra_args:-<none>}"
  echo
}



```