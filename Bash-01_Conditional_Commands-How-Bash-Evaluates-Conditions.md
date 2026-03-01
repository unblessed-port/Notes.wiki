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

The below script works with `[[`. It fails with `[` because it expects a literal match, it's looking for an  actual \*.jpg. The below script provi