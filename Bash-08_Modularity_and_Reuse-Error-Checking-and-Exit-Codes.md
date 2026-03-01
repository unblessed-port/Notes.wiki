# 1. Syntax Checking

`bash -n` will check the syntax of a bash script without executing it.

```bash
bash -n <script>
```

# 2. Exit Code

- `$?` variable holding the exit code of the last command that was run.
	- 0 = success
	- anything else = failure
	- ONLY THE LAST COMMAND

```bash
echo $?
```

# 3. Undefined

- `bash -u` will check for undefined variables

```bash
bash -u <script>
```

# 4. Pipe Status

```bash
# The below will fail
cat /this-file-doesnt-exist | tr , : | grep arthur | cat

echo "${PIPESTATUS[*]}"
1 0 1 0
# cat /this-file-doesnn-exis = fail
# tr , : = success
# grep arthur = fail
# cat = success
```
# 5. Debug

```bash
#!/usr/bin/env bash

first_name='john'
last_name='eddy'

full_name="$first_name $last_name"

if [[ $first_name == 'dave' ]]; then
	echo "oh hey it's dave"
fi

echo "Hello $full_name!"
```

You can debug this and see what it is doing:

```bash
bash -x <script>
+ first_name=john
+ last_name=eddy
+ full_name='john eddy'
+ [[ john == \d\a\v\e ]]
+ echo 'Hello john eddy!'
Hello john eddy!
```

You can also set it program with with the `set -x` command or you can wrap part of the script:

```bash
set -x

first_name='john'
last_name='eddy'

set +x

full_name="$first_name $last_name"

if [[ $first_name == 'dave' ]]; then
	echo "oh hey it's dave"
fi

echo "Hello $full_name!"
```

# 6. `shellcheck`

- Very powerful script checker that will give nice error codes and include reference links

```bash
shellcheck <script>
```

# 7. Time

Show you how long a command runs:

```bash
time <command> 
```