
- `;;` terminates the case statement immediately after executing the associated command list. No further patterns are tested, and execution exits the case block.
    
- `;&` causes execution to continue with the command list of the next case clause, regardless of whether the next pattern matches. This allows for "fall-through" behavior, where multiple case blocks are executed consecutively.
    
- `;;&` causes the shell to test the next pattern list in the statement, if any, and execute the associated command list only if that pattern matches. This continues the case statement execution as if the current pattern had not matched, enabling pattern-based cascading.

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
        case "$name" in
                d*) hello "$name";;
                b*) hello "$name";;
                *) goodbye "$name";;
        esac
done
```

```bash
# Another method for the case statements above: using `|` as an "or" conditional

or name in "$@"; do
        case "$name" in
                d* | b* hello "$name";;
                *) goodbye "$name";;
        esac
done
```

# Case Statement Follow Through

Case statements ends with `;;` will exit once a match is found

You can have it continue by using `;&` instead

```bash
#!/usr/bin/env bash

s='far'

case "$s" in
	d*) echo 'matched d*';&
	dave) echo 'matched dave';&
	f*) echo 'matched f*';&
	foo) echo 'matched foo';&
	*) echo 'matched *';&
esac

output: 
matched f*
matched foo
matched **

# Because f* matched, everything else in the case statement below was executed, regardless of whether it was true or not
```

```bash
#!/usr/bin/env bash

s='dave'

case "$s" in
	d*) echo 'matched d*';;&
	dave) echo 'matched dave';;&
	f*) echo 'matched f*';;&
	foo) echo 'matched foo';;&
	*) echo 'matched *';;&
esac

output:
matched d*
matched dave
matched *

# This ones rules through the whole case statement line by line, executing those that match, and ignoring the ones that do not. This gives a "true" output for each case, but doesn't exit upon the first match.
```