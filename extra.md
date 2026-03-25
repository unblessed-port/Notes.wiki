# `sshpass` Reusable Cheat Sheet

## What `sshpass` does

`sshpass` lets you supply a password to `ssh` non-interactively.

That is useful in labs, scripts, and one-off automation when the target is using password authentication instead of SSH keys.

---

## The key issue in your original function

Your original function used `"$1"`:

```bash
ssh_mt() {
  sshpass -p "$MT_PASS" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$1"
}
```

That only passes the **first argument**.

So this:

```bash
ssh_mt ls -la /tmp
```

would only send:

```bash
ls
```

It would **not** send `-la /tmp`.

For a reusable wrapper, use:

```bash
"$@"
```

That passes **all arguments** correctly.

---

## Recommended reusable version

```bash
export MT_USER="admin"
export MT_HOST="192.168.1.50"
export MT_PASS='SuperSecretPassword'

ssh_mt() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$@"
}
```

---

## What each line means

### Variables

```bash
export MT_USER="admin"
```

- `export`  
  Makes the variable available to child processes.
- `MT_USER`  
  Stores the SSH username.

```bash
export MT_HOST="192.168.1.50"
```

- `MT_HOST`  
  Stores the remote host or IP address.

```bash
export MT_PASS='SuperSecretPassword'
```

- `MT_PASS`  
  Stores the password.

---

## Function breakdown

```bash
ssh_mt() {
```

- Defines a Bash function named `ssh_mt`.

```bash
  SSHPASS="$MT_PASS" sshpass -e ssh \
```

- `SSHPASS="$MT_PASS"`  
  Sets the `SSHPASS` environment variable for this command only.
- `sshpass`  
  Runs the `sshpass` program.
- `-e`  
  Tells `sshpass` to read the password from the `SSHPASS` environment variable.
- `ssh`  
  Launches the SSH client.
- `\`  
  Line continuation character. It tells Bash the command continues on the next line.

```bash
    -o StrictHostKeyChecking=no \
```

- `-o`  
  Passes an SSH configuration option directly on the command line.
- `StrictHostKeyChecking=no`  
  Automatically accepts host keys instead of prompting.

```bash
    -o UserKnownHostsFile=/dev/null \
```

- `UserKnownHostsFile=/dev/null`  
  Prevents SSH from storing host keys permanently.

```bash
    -o LogLevel=ERROR \
```

- `LogLevel=ERROR`  
  Suppresses most SSH informational output and only shows errors.

```bash
    "${MT_USER}@${MT_HOST}" "$@"
```

- `"${MT_USER}@${MT_HOST}"`  
  Builds the target in `user@host` format.
- `"$@"`  
  Passes every argument given to the function, preserving spacing correctly.

```bash
}
```

- Ends the function.

---

## Why `"$@"` matters

### Correct

```bash
ssh_mt ls -la /tmp
```

With `"$@"`, the remote command becomes:

```bash
ls -la /tmp
```

### Incorrect with `"$1"`

If your function used `"$1"`, then:

```bash
ssh_mt ls -la /tmp
```

would only pass:

```bash
ls
```

That is why `"$@"` is the correct choice for a reusable SSH wrapper.

---

## When to use `"$1"` vs `"$@"`

### Use `"$1"` when:
You only want the **first positional argument**.

Example:

```bash
show_first_arg() {
  echo "$1"
}
```

### Use `"$@"` when:
You want to forward **all arguments exactly as they were entered**.

Example:

```bash
forward_all() {
  some_command "$@"
}
```

For SSH wrappers, `"$@"` is usually the right choice.

---

## Basic usage examples

### Run a simple remote command

```bash
ssh_mt whoami
```

### Run a command with arguments

```bash
ssh_mt ls -la /tmp
```

### Run SSH on a different port

```bash
ssh_mt -p 2222 whoami
```

- `-p 2222`  
  Tells SSH to connect to TCP port `2222` instead of the default port `22`.

### Open an interactive shell

```bash
ssh_mt
```

If no remote command is given, SSH opens an interactive session.

---

## Best pattern for complex remote commands

For commands involving:

- semicolons `;`
- pipes `|`
- redirects `>`
- `&&`
- `||`
- `cd` followed by another command

use a second helper:

```bash
ssh_mt_sh() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" \
    bash -lc "$*"
}
```

---

## What this version does

```bash
bash -lc "$*"
```

- `bash`  
  Runs Bash on the remote host.
- `-l`  
  Starts a login shell.
- `-c`  
  Tells Bash to execute the following string as a command.
- `"$*"`  
  Joins all arguments into one command string.

This is useful when you want the remote side to interpret shell syntax.

---

## Examples of complex command usage

```bash
ssh_mt_sh 'uname -a; id; hostname'
```

```bash
ssh_mt_sh 'ip a | grep inet'
```

```bash
ssh_mt_sh 'cd /var/log && ls -lah'
```

---

## Mental rule

Use:

- `ssh_mt` for simple commands and normal arguments
- `ssh_mt_sh` for shell-heavy one-liners

---

## Put it in `~/.bashrc`

```bash
export MT_USER="admin"
export MT_HOST="192.168.1.50"
export MT_PASS='SuperSecretPassword'

ssh_mt() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$@"
}

ssh_mt_sh() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" \
    bash -lc "$*"
}
```

Then reload your shell:

```bash
source ~/.bashrc
```

- `source ~/.bashrc`  
  Reloads your Bash config into the current terminal session.

---

## Install `sshpass`

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install sshpass
```

### Explanation

```bash
sudo
```

- Runs the command with elevated privileges.

```bash
apt update
```

- Refreshes the local package index.

```bash
apt install sshpass
```

- Installs the `sshpass` package.

---

## Minimal copy-paste version

```bash
export MT_USER="admin"
export MT_HOST="192.168.1.50"
export MT_PASS='SuperSecretPassword'

ssh_mt() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$@"
}

ssh_mt_sh() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" \
    bash -lc "$*"
}
```

---

## Minimal usage examples

```bash
ssh_mt whoami
ssh_mt ls -la /etc
ssh_mt -p 2222 id
ssh_mt_sh 'uname -a; id; hostname'
ssh_mt_sh 'ip a | grep inet'
```

---

## Operator thought process

A strong operator does not just think:

> How do I stuff a password into SSH?

They think:

1. How do I make this reusable?
2. How do I avoid breaking quoted commands?
3. How do I separate simple command forwarding from full shell execution?
4. How do I reduce friction for a lab without confusing myself later?

That leads to three good design decisions:

1. Use `-e` instead of `-p`
2. Use `"$@"` for normal argument forwarding
3. Create a second wrapper for shell-heavy commands

---

## Bottom line

Use this as your default function:

```bash
ssh_mt() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" "$@"
}
```

Use this when you need shell features remotely:

```bash
ssh_mt_sh() {
  SSHPASS="$MT_PASS" sshpass -e ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    -o LogLevel=ERROR \
    "${MT_USER}@${MT_HOST}" \
    bash -lc "$*"
}
```



# Windows stuff

```cmd
echo ==== DOMAIN / DC ====
echo %COMPUTERNAME%
echo %USERDOMAIN%
nltest /dsgetdc:%USERDOMAIN%

echo ==== USERS ====
dsquery user -limit 0 | dsget user -samid -display -disabled

echo ==== COMPUTERS ====
dsquery computer -limit 0 | dsget computer -samid -dn -desc

echo ==== GROUPS ====
dsquery group -limit 0 | dsget group -samid -scope -secgrp

echo ==== HIGH-VALUE GROUP MEMBERS ====
dsquery group -name "Domain Admins" | dsget group -members
dsquery group -name "Enterprise Admins" | dsget group -members
dsquery group -name "Administrators" | dsget group -members
dsquery group -name "DnsAdmins" | dsget group -members
dsquery group -name "Server Operators" | dsget group -members
dsquery group -name "Backup Operators" | dsget group -members

echo ==== SHARES ====
net share
net view /domain:%USERDOMAIN%
net view \\%COMPUTERNAME% /all

echo ==== CONNECTIVITY / PIVOT CLUES ====
ipconfig /all
route print
arp -a
netstat -ano
```

```cmd
dsquery user -limit 0 | dsget user -samid -display -disabled
dsquery computer -limit 0 | dsget computer -samid -dn -desc
dsquery group -limit 0 | dsget group -samid -scope -secgrp
dsquery group -name "Domain Admins" | dsget group -members
net share
net view /domain:%USERDOMAIN%
ipconfig /all
route print
arp -a
netstat -ano
```

```powershell
Get-ADUser -Filter * -Properties Enabled | Select SamAccountName,Name,Enabled
Get-ADComputer -Filter * -Properties DNSHostName,Enabled | Select Name,DNSHostName,Enabled
Get-ADGroup -Filter * | Select Name,GroupScope,GroupCategory
Get-ADGroupMember "Domain Admins" | Select Name,ObjectClass,SamAccountName
Get-SmbShare
Get-NetIPAddress
Get-NetRoute
Get-NetNeighbor
Get-NetTCPConnection
```