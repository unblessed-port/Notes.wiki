# nullglob

- shopt -s nullglob
	- **without `nullglob`** → the glob stays literal (`files/*.jpg`)
	- **with `nullglob`** → the glob expands to **nothing** (zero arguments)

```bash
shopt -u nullglob
mkdir empty
ls empty/
printf '<%s>\n' empty/*
<empty/*>

shopt -s nullglob
 printf '<%s>\n' empty/*
<>
 printf '%s\n' empty/*
 # Returns nothing!
```
# dotglob

Allows globing of hidden files. `dotglob` makes `*` actually mean “everything,” including hidden files — which is powerful and dangerous if used carelessly.

```bash
shopt -u dotglob
touch empty/.hidden-file
ls -a empty/
.  ..  .hidden-file

echo empty/*
empty/*

shopt -s dotglob
echo empty/*
empty/.hidden-file
```

# globstar

Enables using `**` pattern to match directories recursively.

```bash
shopt -u globsta
printf '%s\n' *
------------------------
arrays
empty
files
process
words.txt
------------------------
shopt -s globstar
printf '%s\n' **
------------------------
arrays
empty
empty/.hidden-file
files
files/bar.jpg
files/bar.txt
files/baz.jpg
files/baz.txt
files/foo.jpg
files/foo.txt
process
words.txt

```