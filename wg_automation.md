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


```