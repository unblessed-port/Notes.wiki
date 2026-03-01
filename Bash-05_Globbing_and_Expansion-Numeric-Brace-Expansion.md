[[Brace Expansion and Globbing]]

```bash
echo {1,2}
1 2

echo {1..2}
1 2

# Create a range
echo {1..20}
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20
echo {5..10}
5 6 7 8 9 10

# Create a range skipping by 5
echo {1..100..5}
1 6 11 16 21 26 31 36 41 46 51 56 61 66 71 76 81 86 91 96
```

```bash
#!/usr/bin/env bash

for i in foo {1..10} bar {1..4} bar; do
  echo "$i"
done
-----------------------------------------------
foo
1
2
3
4
5
6
7
8
9
10
bar
1
2
3
4
bar
```