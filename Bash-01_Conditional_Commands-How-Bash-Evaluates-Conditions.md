`Test` is built into bash and is also built into your system.

```bash
type -a test

test is a shell builtin
test is /usr/bin/test
test is /bin/test
```

`[` is also built into bash and is also built into your system.

When using single square brackets, you want to quote your expansions because it's being executed like it's a program

```bash
type -a [

[ is a shell builtin
[ is /usr/bin/[
[ is /bin/[

/bin/[ -f /etc/passwd ]
echo $?
0
```

`[[` is a shell keyword.

```bash
type -a '[['

[[ is a shell keyword
```

Keywords are slightly different. They have different rules about how variables are expanded. So you can get away with some stuff using double square brackets that you can't with single square brackets. You don't need to quote your expansions with double square brackets.

Keywords are processed with different rules than built-ins are processed with.

```bash
#!/usr/bin/env bash

if test -f foo.jpg; then
  echo foo.jpg exists
fi
--------------------------------------
touch foo.jpg
./simple1
foo.jpg exists
```

```bash
#!/usr/bin/env bash

if [ -f foo.jpg ]; then
  echo foo.jpg exists
fi
--------------------------------------
./simple2
foo.jpg exists
```

```bash
#!/usr/bin/env bash

if [[ -f foo.jpg ]]; then
  echo foo.jpg exists
fi
--------------------------------------

./simple3
foo.jpg exists
```

So `test`, `[`, and `[[` all operate the same way. You can always use the `[[` with bash since they do everything that `test` and `[` can do but more.

The below script works with `[[`. It fails with `[` because it expects a literal match, it's looking for an  actual \*.jpg. The below script provides wildcard matching:

```bash
#!/usr/bin/env bash

f='test.jpg'
if [[ $f == *.jpg ]]; then
  echo "$f is a jpg file"
else
  echo "$f is not a jpg file"
fi
------------------------------------------
test.jpg is a jpg file
```

To forgo wildcard matching, quote the right hand side of the expansion:

```bash
#!/usr/bin/env bash

f='test.jpg'
if [[ $f == '*.jpg' ]]; then
  echo "$f is *.jpg"
else
  echo "$f is not LITERALLY *.jpg"
fi
---------------------------------------------
test.jpg is not LITERALLY *.jpg
```

If doing numeric comparison, don't use `[[`.  Because there are gotcha's since `[[` expect strings, you have to use the `-gt` notation to get them to evaluate correctly. In bash, use use `((` when comparing numbers to avoid all that:

This fails because `>` inside `[[ ... ]]` is a string comparison operator, not a numeric one. Bash sees this as lexicographic comparison "10" > "9" and thus only interprets 1 vs. 9 and sees that 1 comes before 9. 

```bash
!/usr/bin/env bash

a=9
b=10

if [[ $b > $a ]]; then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi
----------------------------------------------
uh oh
---------------------------------------------
# This would fix the above, but why not just use (( ))?
!/usr/bin/env bash

a=9
b=10

if [[ $b -gt $a ]]; then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi
-----------------------------------------------
10 is greater than 9
```

The correct way:

```bash
#!/usr/bin/env bash

a=9
b=10

if ((b > a)); then
	echo "$b is greater than $a"
else
	echo "uh oh"
fi
```