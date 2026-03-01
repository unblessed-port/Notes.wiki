```bash
#!/usr/bin/env bash

declare -A arr # You must declare it this way in bash

arr[foo]=1
arr[bar]=2
arr[baz]=3

for key in "${!arr[@]}"; do
		value=${arr[$key]}
		echo "got $key=$value"
done

output:
got foo=1
got bar=2
got baz=3
```
# `IFS`(Internal Field Separator) variable breaks up array with character designated

```bash
#!/usr/bin/env bash

array=(
		foo
		bar
		baz
		'hello world'
)

IFS=,
echo "array is: ${array[*]}"

output:
array is: 0,1,2,3
```