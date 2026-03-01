`(( ))` denotes arithmetic expressions

- Strings are turned into 0's in Bash which will cause problems, so you may want to check that the input is what you want.

```bash
#!/usr/bin/env bash

a=2
b=3
# Ensure a is a number
[[ $a == [0-9*]]

thing=$(( $a + $b ))
echo "$thing"
```

```bash
#!/usr/bin/env bash

# Increment by 1
i=0
((i++))
 
 echo "i is $i"
 
------------------------------------------

i is 1

------------------------------------------

# Multiplication
i=2
((i *= 5))
echo "i is $i"

------------------------------------------

i is 10
```