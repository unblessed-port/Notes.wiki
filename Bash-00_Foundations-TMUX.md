# Basics
`Ctrl + b` ->  default prefix
`prefix` + `"` -> split screen horizontally
`prefix` + `%` -> split screen vertically

`Ctrl` + `d` -> detaches pane, keeps running in background
`prefix` + `x` -> kill pane

`prefix` + `z` -> toggle zoom

`prefix` + `c` -> create new window
`prefix` + `<number>` -> toggles between windows 
`prefix` + `n` -> go to next window
`prefix` + `p` -> go to previous window

`prefix` + `(` -> go to previous session 
`prefix` + `)` -> go to next session

`prefix` + `s` -> opens tmux session manager
# Commands
`prefix` + `:` -> tmux prompt
	Has tab completion
		`rename-window`
		
`tmux detach` -> detaches tmux and goes back to a regular terminal
`tmux ls` -> lists all tmux sessions
`tmux attach` -> attaches to tmux session
`tmux attach -t <session name>` -> attaches to specific tmux session

I can make a `~/.tmux.conf` file and make key-bind edits
In tmux CLI, I then `source-file ~/.tmux.conf`