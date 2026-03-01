```bash
#!/usr/bin/env bash

get_target() {
  while true; do
    read -rp "Enter target ip: " ip

    if [[ -n "$ip" ]]; then
      break
    fi

    echo "Target cannot be empty"
  done
}

get_port() {
  while true; do
    read -rp "Enter your port (Default 80): " port

    if [[ -z "$port" ]]; then
      port=80
      break
    fi

    if [[ "$port" == 80 || "$port" == 443 ]]; then
      break
    else
      echo "Port must be either 80 or 443"
    fi
  done
}

set_scheme() {
  if [[ "$port" == 443 ]]; then
    scheme=https
  else
    scheme=http
  fi
}

execute() {
  if nc -z -W 1 "$ip" "$port" >/dev/null 2>&1; then
    echo "Using $scheme://$ip:$port -> OPEN"
  else
    echo "Using $scheme://$ip:$port -> CLOSED"
  fi
}

main() {
  get_target
  get_port
  set_scheme
  execute
}

main
```

```bash
#!/usr/bin/env bash

get_host() {
  while true; do
    read -rp "Enter the host: " host

    if [[ -n "$host" ]]; then
      break
    fi

    echo "Host cannot be empty!"
  done
}

classify_host() {
  if [[ "$host" == "localhost" || "$host" == "127.0.0.1" ]]; then
    class="LOCAL"
  elif [[ "$host" == 10* || "$host" == 192.168.* || "$host" =~ ^172\.(1[6-9]|2(0-9)|3(0-1))\. ]]; then
    class="PRIVATE"
  else
    class="PUBLIC"
  fi
}

check_status() {
  if ping -c 1 "$host" >/dev/null 2>&1; then
    status="UP"
  else
    status="DOWN"
  fi
}

get_host
classify_host
check_status

echo "Class: $class"
echo "Status: $status"
```

```bash
#!/usr/bin/env bash

get_host() {
  while true; do

    read -rp "Enter a host: " host

    if [[ -n "$host" ]]; then
      break
    fi

    echo "Host must not be empty!"
  done
}

get_quiet_mode() {
  while true; do

    read -rp "Do you want to use a quiet probe (Y/N)?: " probe

    if [[ "$probe" == "Y" || "$probe" == "y" ]]; then
      quiet=yes
      break
    elif [[ "$probe" == "N" || "$probe" == "n" ]]; then
      quiet=no
      break
    else
     echo "Enter y or n"
    fi

  done
}

do_ping() {
  if [[ "$quiet" == yes ]]; then
    if ping -c 3 -W 1 "$host" >/dev/null 2>&1; then
      echo "UP!"
    else
      echo "DOWN!"
    fi
  else
    if ping -c 3 -W 1 "$host"; then
      echo "UP!"
    else
      echo "DOWN!"
    fi
  fi
}

main () {
  get_host
  get_quiet_mode
  do_ping
}

main
```

```bash
#!/usr/bin/env bash

get_host() {
  while true; do
    read -rp "Enter the host: " host

    if [[ -n "$host" ]]; then
      break
    fi

    echo "Host must not be empty!"
  done
}

do_ping() {
  output=$(ping -c 1 -W 1 "$host" 2>&1)
  status=$?

  if (( status == 0 )); then
    time_ms=$(printf '%s\n' "$output" | grep -o 'time=[0-9.]*' | cut -d= -f2)
    echo "$time_ms"
  else
    echo "Down"
  fi
}

get_host
do_ping
```

```bash
#!/usr/bin/env bash

get_host() {
  while true; do
    read -rp "Enter the host: " host

    if [[ -n "$host" ]]; then
      break
    fi

    echo "Host must not be empty!"

  done
}

get_mode () {
  while true; do

  read -rp "What mode? (quick/strict): " mode

    if [[ "$mode" == "quick" || "$mode" == "q" ]]; then
      mode=quick
      break
    elif [[ "$mode" == "strict" || "$mode" == "s" ]]; then
      mode=strict
      break
    else
      echo "Enter quick/q or strict/s"
    fi
  done
}

ping_type() {
  if [[ "$mode" == "quick" ]]; then
    if ping -c 1 "$host" >/dev/null 2>&1; then
      echo "UP"
    else
      echo "DOWN"
    fi
  else
    ok=0

    for i in 1 2 3; do
      if ping -c 1 "$host" >/dev/null 2>&1; then
        ((ok++))
      fi
    done

    if (( ok == 3 )); then
      echo "UP"
    elif (( ok > 0 )); then
        echo "FLAKY"
    else
      echo "DOWN"
      fi
    fi
}

get_host
get_mode
ping_type
```