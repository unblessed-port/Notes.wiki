
```bash
#!/usr/bin/env bash

array=(foo bar baz)
echo "array"

output:
array
# Only outputs the first variable in an array
```

```bash
#!/usr/bin/env bash

array=(foo bar baz)

echo "${array[0]}"
echo "${array[1]}"
echo "${array[2]}"
echo "${array[3]}"

echo "${array[-1]}"
echo "${array[-2]}"

idx=2
echo "idx: ${array[$idx]}" # `$` is optional
echo "idx: ${array[idx]}" # `$` is optional when indexing into indexed/numeric arrays

output:
foo
bar
baz
<blank>

# You can index negatively
baz
bar

idx: bax
idx: baz
```

# To Properly Iterate Over An Array (Not Strings!)

```bash
#!/usr/bin/env bash

array=(foo bar baz)

for item in "${array[@]}"; do
	echo "Item is: $item"
done

item is: foo
item is: bar
item is: baz
```

# Array in an array 

```bash
#!/usr/bin/env bash

first_array=(foo bar baz)

second_array=("${first_array[@]}")

for item in "${second_array[@]}"; do
	echo "Item is: $item"
done
```

# Push onto an Array

```bash
#!/usr/bin/env bash

first_array=(foo bar baz)

second_array=("${first_array[@]}")
second_array+=(buddy guy joe)

for item in "${second_array[@]}"; do
	echo "Item is: $item"
done
```