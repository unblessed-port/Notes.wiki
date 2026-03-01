Contains special bash variables which I tried to separate out to: [[Special Variables]] 

```bash
#!/usr/bin/env bash

hello() {
        local s=$1
        echo "hello $s!"
}

goodbye() {
        local s=$1
        echo "goodbye $s!"
}

if (($# == 0)); then
        echo 'name required!' >&2
        exit 1
fi

for name in "$@"; do
		if [[ $name == d* ]]; then
			hello "$name"
		elif [[ $name == b* ]]; then
			hello "$name"
		else
			goodbye "$name"
		fi       
done
```

 -  Function `hello` takes 1 argument and calls it `s`
	 - `$1` is a special variable for the 1st argument in the script
 - Function `goodbye` is similar
 - The first `if` statement uses (( because it is arithmetic expression
	 - `$#` is a special variable for how many arguments we were given
	 - In this case, if the amount of arguments inserted by the user is equal to 0, then they gave no arguments, so the programs exits out with an error code.
	 - `>&2` redirects to STDERR
	 - `exit 1` exits with code 1, error, stops the script and ends
 - `$@` special variable to expand array as needed
 - `d*` wildcard operation checking if the name starts with d.  Can't be quoted because then it will literally look for "d*"
### The three standard streams (stdin, stdout, stderr)

| Stream | Name            | File Descriptor | Purpose                          |
| ------ | --------------- | --------------- | -------------------------------- |
| stdin  | standard input  | `0`             | Data coming **into** the program |
| stdout | standard output | `1`             | Normal program output            |
| stderr | standard error  | `2`             | Error messages / diagnostics     |

