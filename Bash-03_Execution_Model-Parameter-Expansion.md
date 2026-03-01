- comma , is to lower
- carrot ^ is to upper

```bash
s='dave eddy'
echo $s
dave eddy

# Quotes don't change anything
echo "$s"
dave eddy

# Curlys don't change anything either
echo "${s}"
dave eddy

# Returns the length of the string
echo "${#s}"
9

# Capitalizes the first letter of the string
echo "${s^}"
Dave eddy

# Capitalizes the whole string
echo "${s^^}"
DAVE EDDY

# Capitalizes only characters matching d
echo "${s^^d}"
Dave eDDy

# Single carroe means capitalize only the first d that you see
echo "${s^d}"
Dave eddy

# DOES NOT WORK B/C WE MUST SPECIFY A PATTERN
echo "${s^da}"
dave eddy

# Pattern specified with [square brackets], matches d and a and capitalizes them
echo "${s^^[da]}"
DAve eDDy

# Looks the same ...
echo "${s,,}"
dave eddy

# ,, is lower case
s='DAVE EDDY'
echo "${s,,}"
dave eddy

# Single comma will just make the first character lower case
echo "${s,}"
dAVE EDDY

# Lower case every instance of capital D
echo "${s,,D}"
dAVE EddY

# Lower case D's and A's with pattern notation
echo "${s,,[DA]}"
daVE EddY
```

# 2. Set Default Values

When the below script is run without arguments, it auto populates with the user variable.

```bash
#!/usr/bin/env bash

name=${1:-USER}
echo "hello $name"
echo 'done'

hello user
done
```

# 3. Set Argument to be required

```bash
#!/usr/bin/env bash

name=${1?'You must supply a name'}
echo "hello $name"
echo 'done'

-------------------------------------------------------

./parameter-expansion
./parameter-expansion: line 3: 1: You must supply a name

./parameter-expansion john
hello john
done
```

To ensure the user can't input can't be an empty string use `:?`

```bash
#!/usr/bin/env bash

name=${1:?'You must supply a name'}
echo "hello $name"
echo 'done'
```

# 4. Find and Replace

While you can use `tr` you can also just do it in bash

- /a is what I want to find and then /o is what I want to replace it with > Single substitution
- //a would be for every time it is found

```bash
path='/home/dave/foo.txt'
echo $path
/home/dave/foo.txt

echo $path |  tr a o
/home/dove/foo.txt

echo ${path/a/o}
/home/dove/foo.txt

# What about in reverse?
echo ${path//o/a}
/hame/dave/faa.txt
```

- Can also be done with patterns

```bash
echo ${path//[af]/o}
/home/dove/ooo.txt
```

You can also "replace in place" meaning add characters around certain characters using `&`

```bash
echo ${path//[davf]/___&___}
/home/___d______a______v___e/___f___oo.txt
```

# 5. Deletions

- From left to right
	- '#' means "from the beginning of the line"
	- `*` means "match anything"
	- / means "up until the first slash and delete it and stop"
	- `##` means "delete every single slash"

```bash

echo ${path#*/}
home/dave/foo.txt

echo ${path##*/}
foo.txt
```

- From right to left
	- `%` means "from the right to the left"
	- `/*` means "match up to the first / and delete it and everything to the right"
	- `%%` means "delete everything"

```bash
echo ${path%/*}
/home/dave
```

# 6. Sub Strings

- `:` creates substrings and the number after is the character we want to start with

```bash
s='dave eddy'
echo $s
dave eddy

echo ${s}
dave eddy

echo ${s:0}
dave eddy

echo ${s:1}
ave eddy

echo ${s:2}
ve eddy

# Start at 0 but I only want 2 characters from it
echo ${s:0:2}
da

# Start at 0 but I only want 4 characters from it
echo ${s:0:4}
dave

echo ${s:0:6}
dave e

# Start 2 characters in going backwards
echo ${s: -2}
dy

echo ${s: -4}
eddy

# Start at the 1st character and go until the 2nd to last character
echo "${s:1: -1}"
ave edd
```