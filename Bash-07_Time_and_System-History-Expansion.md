`!!` - "give me the previous command"

```bash
# Forgot sudo?
<command>
sudo !!
```

`!$` - "give me the last argument of the last command that we ran"

```bash
mkdir testdir
cd !$
# Expands to:  cd testdir
```

`!<history number` - "run this command from history"

```bash
history
648  echo $var1
649  vim $var1
650  vi ~/.bashrc
651  ~/.bashrc --help
652  sudo ~/.bashrc --help
653  cd root
654  cd /root
655  sudo cd /root
656  cd
657  cd /root
658  history

!648

echo $var1
hello arthur
```

CTRL+r opens reverse-i-search allowing you to search your history.  You can start with 'p' for example and then CTRL+r to jump to the next one. CTRL+c to break out.

