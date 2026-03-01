# 1. To iterate over a list of items

```bash
#!/usr/bin/env bash

for thing in foo bar baz bat; do
	echo "thing is $thing"
done

thing is foo
thing is bar
thing is baz
thing is bat
```

- `$@` represents a special variable, as long as quotes, that will expand to be an array of all the arguments.

```bash
#!/usr/bin/env bash

for thing in "$@"; do
	echo "thing is $thing"
done
```

```bash
#!/usr/bin/env bash

for thing in {a..f}; do
	echo "thing is $thing"
done

thing is a
thing is b
thing is c
thing is d
thing is e
thing is f

for thing in {1..5}; do
	echo "thing is $thing"
done

thing is 1
thing is 2
thing is 3
thing is 4
thing is 5
```

# 2. Math Mode/Arithmetic-based loops

- The `for (( ... ))` syntax is used for arithmetic-based loops, similar to traditional C-style for loops. It allows you to specify initialization, a condition, and an increment expression all within parentheses. For example:

```bash
#!/usr/bin/env bash

max=5
for ((i = 0; i < max; i++)); do
        echo "thing is $i"
done
```

- This loop initializes `i` to 0, continues while `i` is less than `max`, and increments `i` after each iteration.