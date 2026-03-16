# Set Relative Line Numbers in VIM
```bash
:set rnu
```
# Set Highlight Search in VIM
```bash
set hlsearch
```
# Search & Reverse Search
`/`
`n` -> forward
`N` -> backwards

`?` -> search in reverse from cursor
# Insert vs. Append vs. Insert Line
`i` -> inserts and places cursor to the LEFT of the blinker
`a` -> appends and places cursor to the RIGHT of the blinker
`I` -> inserts and places cursor to the START OF THE LINE
`A` -> appends and places cursor to the END OF THE LINE.
`o` -> inserts new line BELOW current line
`O` -> inserts new line ABOVE current line
# True Start/End of Line
`0` -> move to true `0` or start of line
`$` -> move to true end of line
# Word Movement
`w` -> move forwards to start of next word
`b` -> move backwards to start of last word
`e` -> move to the END of the word
# Document Movement
`gg` -> moves to the top of the document
`G` -> move to the last line of the document
`M` -> move to the middle of the visible screen
`zz` -> scrolls so that current line is in the middle
# Delete & Un-do/Re-do
"Deleting" is really cutting and `d`  usage placed that content in a register. 
`d` + `w` -> deletes word
`u` -> undo
`dd` -> deletes entire line
`ctr` + `r` -> re-do (un-do's un-do)
# Find
`f` + `<character` + `;` -> finds first occurrence of that character in that line and jumps to next
`,` (in place of `;`) -> goes backward
# Search for word under cursor
use:  `*`
lowercase `n` -> moves forward
uppercase `n` -> move backward
# Easy find and replace
`*` to highlight the word you are hovering over
`cgn` to replace the word
`Esc` to get out of insert mode
`n.` to go to next word and replay
# Change In Word
use: `c + i + w` -> replace with what you want
go back to normal mode
press `n` to go to next word
press `.` to replay
# In vs. Around
`i` -> inner:  selects the content inside a delimiter, excluding the delimiter
`a` -> around: select the content around a delimiter, including the delimiter
## Examples:
`di(` -> deletes everything inside the first `(`
`da(` -> deletes everything inside the first `(` including the `()`
`ci"` -> change in quotes 
# Substitute
use: `:%s/<what-to-match>/<what-to-sub-with/g` -> `g` changes everything globally
use: `:%s/<what-to-match>/<what-to-sub-with/gc` -> `c` asks for confirmation each time
if word is already highlighted with `*`, you can:
use: `:%s//<what-to-sub-with>`
# Visually Highlight In Word
use: `v + i + w`
yank: `y`
paste: `p`
# Yank Inside Word vs. Yank Word
Accomplishes the same as above
use: `y + i + w`
Caveat:  This allows yanking of the entire word, regardless of where cursor is.

use: `y` + `w` 
Caveat: Yanks from the cursor to the end of the word
# Yank Entire Line
`yy` -> yanks entire line
# Paste

`p` -> paste to the RIGHT of the cursor (whole line is pasted BELOW of current)

`P` -> paste the the LEFT of the cursor (whole line is pasted ON TOP of current)

# View Register
`:reg`
# Paste Register
`"<reg#> + p` 
# Yank to Register
`" + <reg#> + y ` --- `"7y` (yanks to 7th register)
# Yank to global clipboard 
May not work on older vim versions, servers, or embedded systems due to this feature needing X11 libraries.
Check the ":version" output for the flag `+clipboard` or `-clipboard`.  The former means clipboard support is present while the latter means your Vim does not contain clipboard support

`+` special register to copy to global clipboard

uses actual plus: `"+y` -> allows copying out of vim
# Visual Mode
`v` -> Enter visual mode character-by-character
`Ctrl + v` -> Enter visual mode block wise. You can just movement keys to highlight or just highlight up/down
# Replace Mode
`R` -> Enter replace mode
# Macros
`q` -> starts recording
`<select_register_to_store>` (for example:  `h`)
`<complete_keys`
`q` -> stops recording

use:  `@ + register` 
use:  `5 + @ + register` -> replays it 5 times
# Hex
For debugging binary files or messing with memory dumps
`:%!xxd` converts a file into a hex dump
`:%xxd -r` converts a file back
# Filter text through shell commands

Enter Visual Mode (shift+v)
high light text
hit !(command)
ex.
!rev (reverses text)
# Splat output of shell commands into buffer
```bash
:r!whoami
:r!date
```


--- 
# Vim top 25

| #   | What                     | Keys / Command      | Notes                                |
| --- | ------------------------ | ------------------- | ------------------------------------ |
| 1   | Enter insert             | `i`                 | before cursor                        |
| 2   | Enter append             | `a`                 | after cursor                         |
| 3   | New line below           | `o`                 | enters insert                        |
| 4   | New line above           | `O`                 | enters insert                        |
| 5   | Undo                     | `u`                 |                                      |
| 6   | Redo                     | `Ctrl-r`            |                                      |
| 7   | Repeat last change       | `.`                 | huge leverage                        |
| 8   | Move by words            | `w` / `b` / `e`     | next / back / end                    |
| 9   | Start / end line         | `^` / `$`           | `^` = first non-blank                |
| 10  | Top / bottom file        | `gg` / `G`          |                                      |
| 11  | Half page scroll         | `Ctrl-d` / `Ctrl-u` | down / up                            |
| 12  | Search forward           | `/pattern`          | `Enter` to jump                      |
| 13  | Next / prev match        | `n` / `N`           | direction-aware                      |
| 14  | Search word under cursor | `*` / `#`           | forward / backward                   |
| 15  | Delete word              | `dw`                | motion form                          |
| 16  | Delete line              | `dd`                | counts work: `5dd`                   |
| 17  | Delete to end of line    | `d$` (or `D`)       |                                      |
| 18  | Change word              | `ciw`               | delete word → insert                 |
| 19  | Change to end of line    | `c$` (or `C`)       |                                      |
| 20  | Delete “clean word”      | `daw`               | includes separator space             |
| 21  | Yank line                | `yy`                | counts work: `3yy`                   |
| 22  | Paste after / before     | `p` / `P`           | linewise: below/above                |
| 23  | Visual select            | `v` / `V`           | char / line                          |
| 24  | Indent / unindent        | `>` / `<`           | works in visual mode too             |
| 25  | Replace whole file       | `:%s/pat/repl/gc`   | `c` confirm; drop `c` for no prompts |
|     |                          |                     |                                      |
|     |                          |                     |                                      |
