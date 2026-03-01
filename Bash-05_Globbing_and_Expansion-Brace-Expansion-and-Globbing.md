Brace expansion is compile-time text generation, and when combined with arrays it gives you deterministic, filesystem-independent lists.

That means that brace expansion does NOT rely on the file system. Globbing does. 

[[Numeric Brace Expansion]]

```bash
# Create many files
touch {foo,bar,baz}.{jpg,txt}
ls -1
bar.jpg
bar.txt
baz.jpg
baz.txt
foo.jpg
foo.txt

ports=({8000..8005})
# 8000 8001 8002 8003 8004 8005

targets=(host{1..3}.corp)
# host1.corp host2.corp host3.corp
```

Can be stored in an array:

```bash
#!/usr/bin/env bash

filename='my-file'

arr=( "$filename."{txt,jpg,mov} )

for item in "${arr[@]}"; do
  echo "$item"
done
----------------------------------------------------------------
my-file.txt
my-file.jpg
my-file.mov
```

