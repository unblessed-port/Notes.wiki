- Functions can be placed in a different file and we can make it accessible to any of our bash scripts in this directory
- `source` points to a file named greetings that can contain functions that the script can call upon
- `.` a simple `.` also just works in place of `source`
- in zshell, they are technically the same too, but in zshell `.` always searches the current directory first because directories in $PATH
- Functions are fast and do not require forking to external programs

```bash
source ./lib/greetings

# Or

. ./lib/greetings
```

You can also try to catch an error. The below catches the typo and exits with an exit code 1.

```bash
. ./lib/greetingz || exit 1
```

You can also specify a path. In the below bash will search every directory in ./lib for a program called greetings and if it finds it, it will source it.

```bash
#!/usr/bin/env bash

libdirs=./lib

. -p "$libdirs" greetings || exit 1
```

And to really be efficient, you can built a function that calls source under the hood so you don't need to think where functions are sourced from:

```bash
#!/usr/bin/env bash

my-source() {
		source -p ./lib "$1"
}

my-source greetings || exit 1
```

Never place anything but the minimum you want in a function library, otherwise when called, it will execute all code in the script.  If you want code in it that doesn't execute when called, do this:

```bash
#!/usr/bin/env bash

greet() {
	echo "hello $1"
}

goodbye() {
	echo "goodbye $1"
}

# If we are able to return from this, then we are being sourced
# If not able to use return, then we are not being sourced

if ! (return 2>/dev/null); then
		# We are being called directly
		greet dave
		goodbye john
fi
```