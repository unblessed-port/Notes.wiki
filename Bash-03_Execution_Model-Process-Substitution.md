Command substitution syntax:  $(...)
Process substitution syntax: <(...)
Reverse process substitution: >(...)

- If you find that you're not quoting your variable in the for loop (`$words`) and that makes it work, then its probably something wrong with your script.
- In the below case, `$words` being unquoted results in a proper iteration over the word list
	- It outputs the whole lost and then lists how many words it found.

```bash
#!/usr/bin/env bash

words=$(grep d /home/user/Bash/words.txt)

i=0
for word in $words; do
          echo "$word"
          ((i++))
done
echo "found $i words"
```

However, when quoted, it will not word split, and the loop will only run once, outputting the whole file but saying it only found 1 word.

```bash
#!/usr/bin/env bash

words=$(grep d /home/user/Bash/words.txt)

i=0
for word in "$words"; do
          echo "$word"
          ((i++))
done
echo "found $i words"
```

# Here-strings

- Allow you to pass string directly to stdin of a command
- Syntax:  command <<< string
- The below works but is slow and can be limited with a massive file

```bash
#!/usr/bin/env bash

words=$(grep d /home/user/Bash/words.txt)

i=0
while read -r word; do
          echo "$word"
          ((i++))

done <<< "$words"

echo "found $i words"
```
# Process Substitution

The big perk here is that we can start streaming/iterating over the data before `grep` is even done loading the file into memory. Much faster. A potential problem is we don't yet know if grep fails or not, but not something that will happen in this scenario.

```bash
#!/usr/bin/env bash

i=0
while read -r word; do
          echo "$word"
          ((i++))

done < <(grep a /home/user/Bash/words.txt)

echo "found $i words"
```