# 1. Invariant Pattern

```bash
while true; do
  read -rp "Prompt: " var

  if [[ valid ]]; then
    break
  fi

  echo "Invalid input"
done
```

Example:

```bash
#!/usr/bin/env bash

banner() {
  echo "================="
  echo "HTTP RECON TOOL"
  echo "================="
}

get_target() {
  while true; do
    read -rp "Enter your target IP: " target

    if [[ -n "$target" ]]; then
      break 
    fi
    
    echo "Target cannot be empty"
  done
}
# --- MAIN ---
banner
get_target
```

# 2. While loops and Until loops

* start: while < ... commands ... >; do
* complete: done
* While loops work while the condition is true
* Until loops are the opposite of while loops

```bash
#!/usr/bin/env bash

while [[ -f file.txt ]]; do
	echo 'file.txt exists and is a file'
	sleep 1
done

echo 'file is gone'

--------------------------------------------------

until [[ -f file.txt ]]; do
	echo 'file.txt does not exist'
	sleep 1
done

echo 'file exists'
```