# Installation and Shell Integration
Install it

```bash
nvim ~/.bashrc
```
add:
```bash
# Set up fzf key bindings and fuzzy completion
eval "$(fzf --bash)"
```

# Basic FZF shortcuts
`Ctrl-R` --> open fzf history search
`Ctrl-T` --> open fzf file picker
`Alt-C` --> fuzzy cd
# Open FZF with a preview pane

```bash
fzf --preview="cat {}"
```

#  Nicer FZF preview pane with batcat

```bash
fzf --preview="batcat --color=always {}"
```

# Search for file and open in editor of choice

```bash
nvim $(fzf --preview="batcat --color=always {}")
```

Note: This and below will still open nvim even if you exit the search. Fix it with conditions or some --bind i think is part of fzf?
# Open multiple files

```bash
nvim $(fzf -m --preview="batcat --color=always {}")
```

Use the `tab` key to select multiple files
Then hit enter
In nvim:  `:tab all`

All the files are pushed into tabs and you can navigate with:
`gt` --> move to next tab
`gT` --> move to previous tab
# Alias the above 

```bash
nvim ~/.bashrc
```

(Kali uses zshell at ~/.zshrc)

then add:
```bash
alias <something>='nvim $(fzf -m --preview="batcat --color=always {}")'
```

```bash
source ~/.bashrc
```

# Fuzzily find directories

```bash
cd ~/scripts/**
```

`**` --> tells fzf to fuzzily find from here
hit `tab` and a drop down with appear with the remaining dirs
# Kill Processes
```bash
kill -9 **
```
hit `tab`

# Easily see alias (zshell only)
```bash
unalias **
```
hit `tab`
Does NOT edit the shell file, it only removes it for the current shell session.
