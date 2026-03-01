```bash
echo hello
hello

# Single quotes prevent expansion of variables!
echo 'hello'
hello

# Single quotes prevent expansion of variables!
'hello $USER'
hello $USER

# Double quotes expand expansions
echo "hello $USER"
hello arthur
```

Special characters can be expanded with `-e` on `echo` but we can also just do it in bash.

`$` lets bash interpret escape sequences. Examples:

|Escape|Meaning|
|---|---|
|`\n`|newline|
|`\t`|tab|
|`\\`|backslash|
|`\'`|single quote|
|`\x41`|hex byte (`A`)|
|`\u263A`|Unicode|

It does **not** perform:
- variable expansion (`$USER`)
- command substitution (`$(whoami)`)
- arithmetic expansion (`$((1+1))`)
- globbing (`*`)
## Important distinction

|Syntax|Purpose|
|---|---|
|`'...'`|raw literal|
|`$'...'`|C-style escape literal|
|`"..."`|shell-expanded string|
|`$"...“`|❌ not a thing|

The `$` **only** has meaning _when immediately before single quotes_.

```bash
# This just prints the literal string
echo "hello\t$USER"
hello\tarthur

# This tells echo to read a backslash tab and turn it into a tab character!
echo -e "hello\t$USER"
hello	arthur

# $ means expand special characters
echo $'hello\t$USER'
hello	$USER

# You can't actually print hello and interpret $USER this way, you need either echo -e or printf

# You can also new line
echo $'foo\nbar'
foo
bar

# or tab vertically
echo $'foo\vbar\vbaz'
foo
   bar
      baz
```