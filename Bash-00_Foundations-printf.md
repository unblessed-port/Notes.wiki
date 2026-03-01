```bash
s='hello world'
printf '%s\n' "$s"
hello world

printf 'my string is (%s)\n' "$s"
my string is (hello world)

# Pad argument up to 10 using spaces and right justify
printf '%10s %10s\n' hello world
     hello      world

printf '<%5s> <%5s>\n' a b
<    a> <    b>

# Pad argument up to 10 using spaces and left justify
printf '%-10s %-10s\n' hello world
hello      world

printf '<%-5s> <%-5s>\n' a b
<a    > <b    >

# Another way
printf '<%*s>\n' 20 hello
<               hello>

printf '<%-*s>\n' 20 hello
<hello               >

# Pad number with zeros
printf '%05d\n' 55
00055

# Can also store a variable
printf -v var1 'hello %s\n' arthur
echo $var1
hello arthur
```