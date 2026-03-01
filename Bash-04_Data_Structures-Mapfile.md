`mapfile` is the same thing as `readarray`.

Basic way to read a file into an array.

```bash
cat data.txt
why hello there
my name is arthur
this is a lab about mapfile
```

```bash
#!/usr/bin/env bash

array=()

# read file into array. Each time there is a new line, it is pushed into array
while read -r line; do
  array+=("$line")
done < data.txt

# print array
printf '<%s>\n' "${array[@]}"
----------------------------------------------
<why hello there>
<my name is arthur>
<this is a lab about mapfile>
```

`mapfile`

```bash
#!/usr/bin/env bash

# -t removes trailing DELIM so that it prints normally
mapfile -t array < data.txt

# print array
printf '<%s>\n' "${array[@]}"
-----------------------------------------------
<why hello there>
<my name is arthur>
<this is a lab about mapfile>
```

`mapfile` does read the whole thing into memory, so be careful if it's a large file.

```bash
#!/usr/bin/env bash

# -n 2 force it to only read 2 lines
mapfile -t -n 2 array < data.txt

# print array
printf '<%s>\n' "${array[@]}"
-------------------------------------------------
<why hello there>
<my name is arthur>
```