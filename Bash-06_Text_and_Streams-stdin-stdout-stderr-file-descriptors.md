## Core Idea

Every command in Bash communicates through **streams**.

These streams are identified by **file descriptors (FDs)**.

| Stream | Name            | File Descriptor | Purpose                          |
| ------ | --------------- | --------------- | -------------------------------- |
| stdin  | standard input  | `0`             | Data coming **into** the program |
| stdout | standard output | `1`             | Normal program output            |
| stderr | standard error  | `2`             | Error messages / diagnostics     |
Commands write output to these streams **independently** of their exit status.

---
## stdin (FD 0)

**Where input comes from**

Defaults to:

- keyboard
- redirected file
- previous command via a pipe
### Examples

```bash
command < input.txt

echo "data" | command
```

**Cyber uses**

- feeding targets into tools
- chaining recon commands
- automation pipelines

---
## stdout (FD 1)

**Normal output**

Defaults to:

- terminal
### Examples

```bash
echo "scan complete"

nmap target > results.txt
```

**Cyber uses**

- capturing scan results
- piping output to parsers
- logging normal behavior

---
## stderr (FD 2)

**Error and diagnostic output**

Defaults to:

- terminal
### Examples

```bash
nmap target 2> errors.log

ping host 2>/dev/null
```

**Cyber uses**

- suppressing noise
- separating errors from results
- debugging failed probes

---
## Redirection Operators

| Operator | Meaning                  |
| -------- | ------------------------ |
| `<`      | redirect stdin           |
| `>`      | redirect stdout          |
| `>>`     | append stdout            |
| `2>`     | redirect stderr          |
| `&>`     | redirect stdout + stderr |
| `2>&1`   | send stderr to stdout    |

---

## Common Patterns

### Silence all output

```bash
command >/dev/null 2>&1
```

### Capture output, ignore errors

```bash
command > output.txt 2>/dev/null
```

### Pipe only stdout

```bash
command | grep pattern
```

### Pipe both stdout and stderr

```bash
command 2>&1 | grep pattern
```

---
## Mental Model

```lua
stdin  → data IN
stdout → normal data OUT
stderr → problems / diagnostics
exit code → success or failure
```

```lua
                         ┌───────────────┐
                         │   Keyboard    │
                         └───────┬───────┘
                                 │
                                 ▼
                            stdin (FD 0)
                                 │
                                 ▼
                        ┌─────────────────┐
                        │     COMMAND     │
                        └───────┬─────────┘
                                │
               ┌────────────────┴───────────────┐
               │                                │
               ▼                                ▼
        stdout (FD 1)                     stderr (FD 2)
               │                                │
               │                                │
       ┌───────┴────────┐              ┌────────┴───────┐
       │    Terminal    │              │    Terminal    │
       └────────────────┘              └────────────────┘

```

```lua

REDIRECTION & PIPE FLOW (stdin / stdout / stderr)
--------------------------------------------------
> file   (redirect stdout only)

stdout ───────────────► file
stderr ───────────────► terminal

--------------------------------------------------
2> error.log   (redirect stderr only)

stdout ───────────────► terminal
stderr ───────────────► error.log

--------------------------------------------------
>/dev/null 2>&1   (silence everything)

stdout ───────► /dev/null
stderr ───────► /
                 (same destination as stdout)

--------------------------------------------------
Pipe ( | )   (pipe stdout only)

stdout ───────────────► stdin (next command)
stderr ───────────────► terminal

--------------------------------------------------
Pipe both streams ( 2>&1 | )

stdout ───────────────► stdin (next command)
stderr ───────┐
              └──────► stdin (next command)

```