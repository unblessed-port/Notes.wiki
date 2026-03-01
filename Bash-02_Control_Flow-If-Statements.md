if <..............something............>; then

```bash
#!/usr/bin/env bash

# Check to see if $1 is non-empty
if [[ -n $1 ]]; then
	name=$1
else
	read -p 'Enter your name:' name
fi

echo "hello $name"
```

```bash
# This means "If not"
if !

# This means OR
|| 
```

If statements are not good when we need input to a variable to continue.  My example below does work, but the user can break out of it by continually NOT giving input.  Fix it by using a loop / invariant pattern instead: [[[Conditionals](https://github.com/unblessed-port/Notes/wiki/Conditionals)]]

```bash
#!/usr/bin/env bash

banner(){
  echo "================="
  echo "HTTP RECON TOOL"
  echo "================="
}

get_target(){
  echo "Enter your target IP:"
  read -r target

  if [[ -n "$target" ]]; then
    return
  else
    read -rp "You must select a target: " target
  fi
}
# --- MAIN ---
banner
get_target
```