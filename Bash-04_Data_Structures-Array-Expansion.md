- When looping an array, you always want to quote it and use the `@` symbol
- Think in terms of **word boundaries**:
	- `@` → _“Keep array elements separate”_
	- `*` → _“Smash array elements into one string”_

```bash
arr=(foo bar baz)
printf '%s\n' "${arr[@]}"
foo
bar
baz

# Start at 1
printf '%s\n' "${arr[@]:1}"
bar
baz

# Find and replace all a's with o's
printf '%s\n' "${arr[@]//a/o}"
foo
bor
boz

# Remove any sort of Z from the end of the string
printf '%s\n' "${arr[@]%z}"
foo
bar
ba

# Remove any B from the beginning of the string
printf '%s\n' "${arr[@]#b}"
foo
ar
az
```

To "stringify" the elements of an array, you need to have your IDS set to whatever you want to separate them.

```bash
(IFS=_; echo "${arr[*]}")
foo_bar_baz
```