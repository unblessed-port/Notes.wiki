
- Globbing is the shell rewriting your command before it runs. Globs are expanded by the shell, before the command ever executes.
- Related to [[Extended Globbing]]

```bash
ls files/
bar.jpg  baz.jpg  baz.txt  foo.jpg  foo.txt

echo files/*
files/bar.jpg files/baz.jpg files/baz.txt files/foo.jpg files/foo.txt

printf '%s\n' files/*
files/bar.jpg
files/baz.jpg
files/baz.txt
files/foo.jpg
files/foo.txt
```

```bash
# ? means it has to be something
ls files/ba?.txt
files/baz.txt

# Pattern
ls files/ba[abcrz].txt
files/baz.txt

# Mix and match
ls files/ba[abcrz].*
files/bar.jpg  files/baz.jpg  files/baz.txt
```