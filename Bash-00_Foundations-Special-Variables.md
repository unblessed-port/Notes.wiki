# See [[[Chapter 3 Recap](https://github.com/unblessed-port/Notes/wiki/Chapter%203%20Recap)]]
# First CLI arugment

- `$1` represents the first CL argument passed to a script or function

```bash
#!/usr/bin/env bash

name=$1
echo "hello $name"
```

- `set -e` can be placed at the top of bash script to force the script to exit immediately if any command within the script returns a a non-zero status code.

# Expand Array Dynamically

`$@` special variable to expand array as needed
# Appy to Dynamic Number of Argument

`$#` is a special variable for how many arguments we were given