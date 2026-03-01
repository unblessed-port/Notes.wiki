Regex is built into bash. 

`^` matches beginning of the input string
`$` matches end of the input sting

```bash
#!/usr/bin/env bash

re='^(d|j).*$'
input='dave'

if [[ $input =~ $re ]]; then
	echo match

	printf '%s\n' "${BASH_REMATCH[@]}"
	full_string=${BASH_REMATCH[0]}
	name=${BASH_REMATCH[1]}
else
	echo no match
fi
```

BASH_REMATCH

**$BASH_REMATCH** is a special array variable in the Bash shell that stores the results of a regular expression match performed using the `=~` operator within a `[[ ]]` conditional construct.

```bash
#!/usr/bin/env bash

regex='^.*\/(.*) - ([0-9]{4}-[0-9]{2}-[0-9]{2})\..*$'
for f in ./images/*; do
	if ! [[ $f =~ $regex ]]; then
		echo "$f didn't match pattern"
		continue
	fi

	name=${BASH_REMATCH[1]}
	date=${BASH_REMATCH[2]}
	echo "$date: $name"
done
```

### Regex Reference Table
**Regex**
`^.*\/(.*) - ([0-9]{4}-[0-9]{2}-[0-9]{2})\..*$`

| Regex Component | Meaning                             | Purpose in Script Context                         |
| --------------- | ----------------------------------- | ------------------------------------------------- |
| `^`             | Start of line                       | Anchors the match so partial lines do not match   |
| `.*`            | Any characters (greedy)             | Consumes everything before the final path segment |
| `\/`            | Literal forward slash `/`           | Ensures matching occurs after a directory path    |
| `(.*)`          | **Capture Group 1**: any characters | Captures the filename or descriptor portion       |
| `-`             | Literal space–dash–space            | Enforces a strict separator format                |
| `(`             | Start capture group                 | Begins date capture                               |
| `[0-9]{4}`      | Four digits                         | Captures the **year** (YYYY)                      |
| `-`             | Literal hyphen                      | Date separator                                    |
| `[0-9]{2}`      | Two digits                          | Captures the **month** (MM)                       |
| `-`             | Literal hyphen                      | Date separator                                    |
| `[0-9]{2}`      | Two digits                          | Captures the **day** (DD)                         |
| `)`             | End capture group                   | Completes date capture                            |
| `\.`            | Literal dot `.`                     | Escaped to avoid wildcard behavior                |
| `.*`            | Any characters                      | Matches file extension or trailing text           |
| `$`             | End of line                         | Prevents trailing unmatched characters            |
### Captured Values Summary

|Capture Group|Captures|Example|
|---|---|---|
|`\1`|Filename / descriptor|`report_backup`|
|`\2`|Date (YYYY-MM-DD)|`2026-01-17`|
