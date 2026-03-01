**Command substitution** runs a command and replaces it with its output.
```bash
$(command)
`command`
```
Modern Bash uses `$(...)`.
### What actually happens

1. Bash executes the command in a subshell
2. Captures **stdout only**
3. Strips trailing newlines
4. Substitutes the result into the surrounding command

```bash
now=$(date)
echo "Time: $now"
```

`date` runs, its output replaces `$(date)`. You can also easily nest and quote variables:

```bash
#!/usr/bin/env bash

echo "$(echo "$(whoami)")"
```

- - -

- Command substitution occurs in a subshell, meaning my-func in the example below runs outside of the current shell.

```bash
#!/usr/bin/env bash

my-func() {
		echo hi
}

thing=$(my-func)
	echo "thing is: $thing"
```

Modern syntax to force it to run in the main shell, only in Bash 5.3

```bash
#!/usr/bin/env bash

my-func() {
		echo hi
}

thing=${ my-func; )
	echo "thing is: $thing"
```