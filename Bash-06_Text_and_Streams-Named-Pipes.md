A **named pipe**, also known as a **FIFO (First In, First Out)**, is a special type of file in the Linux filesystem that enables communication between unrelated processes.  Unlike regular files, it doesn’t store data permanently—instead, it acts as a temporary conduit for data flowing from a writer process to a reader process in the order it was written.

After creation, the pipe appears in the filesystem with a `p` in the file permissions (e.g., `prw-rw-r--`), indicating it’s a named pipe.

```bash
mkfifo ./pipe
ls -lsa
total 8
4 drwxrwxr-x  2 arthur arthur 4096 Jan 18 13:20 .
4 drwx------ 21 arthur arthur 4096 Jan 18 12:45 ..
0 prw-rw-r--  1 arthur arthur    0 Jan 18 13:20 pipe
```

#### `exec`

- In Bash, `exec` can:
    - Replace the shell (when used with a command), **or**
    - Open / manipulate file descriptors **without** spawning a process
	    - Script below uses the 2nd
#### `{fd}`

- This is **Bash’s dynamic file descriptor syntax**
- Bash:
    - Chooses an unused FD number (e.g., 10, 11, 63)
    - Stores that number in the variable `fd`
#### `<>`

- Open **for reading AND writing**
- Equivalent to:
    - `<` = read
    - `>` = write
- Using `<>` prevents blocking issues that occur when opening FIFOs in read-only or write-only mode    

This is **critical for pipes**.
#### `pipe`

- This must already exist and be a **FIFO**
- Created beforehand with `mkfifo`

```bash
#!/usr/bin/env bash

exec {fd}<>pipe

client() {
	local name=$1

	while true; do
		sleep 3
		echo "[client $name] hello" >&$fd # Redirect stdout of `echo` to the                                               # file descriptor stored in `$fd`
	done
}
# & forks a background job and inherits FD `$fd`
client foo &
client bar &
client baz &

while read -r -u "$fd" line; do
	echo "[read line] $line"
done
--------------------------------------------
[read line] [client foo] hello
[read line] [client bar] hello
[read line] [client baz] hello
[read line] [client foo] hello
[read line] [client baz] hello
[read line] [client bar] hello
```

Conceptually:

```bash
client foo ─┐
client bar ─┼──> FIFO ──> read loop
client baz ─┘

```
