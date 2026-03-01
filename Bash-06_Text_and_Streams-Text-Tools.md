# 1. `tr` translate command, changes 1 character for another

# Important Caveat for `cut` & `tr` - it's not true csv parsing, it's just splitting based on characters

```bash
# Gross:
echo $PATH
/home/kali/.local/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/kali/.dotnet/tools

# Nice: (\ is a special character so it needs to be quoted), \n makes new line
echo $path | tr : '\n'
/home/kali/.local/bin
/usr/local/sbin
/usr/sbin
/sbin
/usr/local/bin
/usr/bin
/bin
/usr/local/games
/usr/games
/home/kali/.dotnet/tools
```

Here is another example:

```bash
# Gross:

cat simple.csv
name,age,city,favorite_color
Alice,30,New York,Blue
Bob,25,Chicago,Green
Charlie,35,Boston,Red
Dana,28,San Francisco,Purple

# Nice: 

cat simple.csv | tr , '\t' # \t makes a new tab
name    age     city    favorite_color
Alice   30      New York        Blue
Bob     25      Chicago Green
Charlie 35      Boston  Red
Dana    28      San Francisco   Purple
```

You can tab white space with:

```bash
tr '[:space:]' '\t'
```
# 2. `cut`

`cut` can extract a section of text from a line and write it to standard output
-f field number
-d field delimiter

```bash
echo "I hack binaries,web apps,mobile apps and just about anything else" | cut -f 2 -d ","

web apps
```

**cut** can be also used on lines in text files. For example, we can extract a list of users from **/etc/passwd** by using **:** as a delimiter and retrieving the first field.

```bash
cut -d ":" -f 1 /etc/passwd
root
deamon
bin
sys
sync
games
```

Another example:

```bash
cat simple.csv | cut -d , -f 1
name
Alice
Bob
Charlie
Dana
```

```bash
cat simple.csv | cut -d , -f 1-2,4 | tr , '\t'
name    age     favorite_color
Alice   30      Blue
Bob     25      Green
Charlie 35      Red
Dana    28      Purple
```

```bash
echo $PATH
/home/user/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/wsl/lib:/mnt/c/Program Files/WindowsApps/MicrosoftCorporationII.WindowsSubsystemForLinux_2.2.4.0_x64__8wekyb3d8bbwe:/mnt/c/Windows/system32:/mnt/c/Windows:/mnt/c/Windows/System32/Wbem:/mnt/c/Windows/System32/WindowsPowerShell/v1.0/:/mnt/c/Windows/System32/OpenSSH/:/mnt/c/Program Files/dotnet/:/mnt/c/Program Files/WireGuard/:/mnt/c/Program Files/PowerToys/:/mnt/c/Program Files/Neovim/bin:/mnt/c/Users/user/AppData/Local/Microsoft/WindowsApps:/home/user/.local/bin:/home/user/.local/bin

echo $PATH | cut -d : -f 5
/usr/bin
```

# 3. `sed`

`sed` is a stream editor using this format:

`sed` 's/pattern/replacement/' -> replace the first occurrence of pattern with replacement
`sed` 's/pattern/replacement/g' -> replaces all occurrences 

```bash
echo "I need to try hard" | sed 's/hard/harder/'
I need to try harder
```

# 4. `awk`

`awk` is a programming language designed for text processing and is typically used as a data extraction and reporting tool.

Two commonly-used features are the **-F** option, which is the field separator, and the **print** subcommand, which outputs the resulting text.

```bash
echo "hello::there::friend" | awk -F "::" '{print $1, $3}'
hello friend
```

The most prominent difference between the **cut** and **awk** examples we showed is that **cut** can only use a single character as a field delimiter, while **awk**, as shown above, is much more flexible. As a general rule, when we start building a command involving multiple string-processing operations, we may want to consider switching to **awk** instead.

Other examples:

```bash
# We can search for fields in /etc/passwd

cat /etc/passwd | grep games | awk -F: '{ print $1, $7 }'
games /usr/sbin//nologin

# But we can also eliminate grep
cat /etc/passwd | awk -F: '$1 == "games" { print $1, $7 }'
games /usr/sbin//nologin

# You can also eliminate cat and read in from that file as standard input (no cat being forked in exec):
< /etc/passwd awk -F: '$1 == "games" { print $1, $7 }'
games /usr/sbin//nologin
```

# 5. `sort` and `uniq`

The `sort` command sorts and the `uniq` command prints only those that are unique 

```bash
< /etc/passwd awk -F: '{ print $7 }' | sort | uniq
/bin/bash
/bin/false
/bin/sync

# uniq -c flag gives you the frequency count

< /etc/passwd awk -F: '{ print $7 }' | sort | uniq -c
1 /bin/bash
6 /bin/false
1 /bin/sync
```

# 6. `wc` word count

```bash
man ls | grep file | wc -l
16 # lines contain the world file somewhere in them

man ls | grep file | wc -w
223 # words in the lines that contain file

man ls | grep file | wc -m
1582 # characters

man ls | grep file | wc
16     223     1582
```