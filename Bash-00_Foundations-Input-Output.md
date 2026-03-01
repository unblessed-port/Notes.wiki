```bash
#!/usr/bin/env bash

# While -r flag for read is not required, it sets "do not allow backslashes to escape any characters"

read -r foo
echo "you said $foo"
```

- BASH will generate a syntax error with the below because there is nothing below the while line
- You can use `true` to pass it on or
- You can use `:` to pass it on.

```bash
#!/usr/bin/env bash

while read -r line; do
	:
done
```

How to read a file line-by-line: Very slow!

```bash
#!/usr/bin/env bash

# Read a file line-by-line

while read -r line; do
	echo "we read line: $line"
done
```