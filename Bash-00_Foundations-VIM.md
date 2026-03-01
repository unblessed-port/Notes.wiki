<!-- obsidian --><h1 data-heading="Set Relative Line Numbers in VIM">Set Relative Line Numbers in VIM</h1>
<pre><code class="language-bash">:set rnu
</code></pre>
<h1 data-heading="Set Highlight Search in VIM">Set Highlight Search in VIM</h1>
<pre><code class="language-bash">set hlsearch
</code></pre>
<h1 data-heading="Search &#x26; Reverse Search">Search &#x26; Reverse Search</h1>
<p><code>/</code><br>
<code>n</code> -> forward<br>
<code>N</code> -> backwards</p>
<p><code>?</code> -> search in reverse from cursor</p>
<h1 data-heading="Insert vs. Append vs. Insert Line">Insert vs. Append vs. Insert Line</h1>
<p><code>i</code> -> inserts and places cursor to the LEFT of the blinker<br>
<code>a</code> -> appends and places cursor to the RIGHT of the blinker<br>
<code>I</code> -> inserts and places cursor to the START OF THE LINE<br>
<code>A</code> -> appends and places cursor to the END OF THE LINE.<br>
<code>o</code> -> inserts new line BELOW current line<br>
<code>O</code> -> inserts new line ABOVE current line</p>
<h1 data-heading="True Start/End of Line">True Start/End of Line</h1>
<p><code>0</code> -> move to true <code>0</code> or start of line<br>
<code>$</code> -> move to true end of line</p>
<h1 data-heading="Word Movement">Word Movement</h1>
<p><code>w</code> -> move forwards to start of next word<br>
<code>b</code> -> move backwards to start of last word<br>
<code>e</code> -> move to the END of the word</p>
<h1 data-heading="Document Movement">Document Movement</h1>
<p><code>gg</code> -> moves to the top of the document<br>
<code>G</code> -> move to the last line of the document<br>
<code>M</code> -> move to the middle of the visible screen<br>
<code>zz</code> -> scrolls so that current line is in the middle</p>
<h1 data-heading="Delete &#x26; Un-do/Re-do">Delete &#x26; Un-do/Re-do</h1>
<p>"Deleting" is really cutting and <code>d</code>  usage placed that content in a register.<br>
<code>d</code> + <code>w</code> -> deletes word<br>
<code>u</code> -> undo<br>
<code>dd</code> -> deletes entire line<br>
<code>ctr</code> + <code>r</code> -> re-do (un-do's un-do)</p>
<h1 data-heading="Find">Find</h1>
<p><code>f</code> + <code>&#x3C;character</code> + <code>;</code> -> finds first occurrence of that character in that line and jumps to next<br>
<code>,</code> (in place of <code>;</code>) -> goes backward</p>
<h1 data-heading="Search for word under cursor">Search for word under cursor</h1>
<p>use:  <code>*</code><br>
lowercase <code>n</code> -> moves forward<br>
uppercase <code>n</code> -> move backward</p>
<h1 data-heading="Change In Word">Change In Word</h1>
<p>use: <code>c + i + w</code> -> replace with what you want<br>
go back to normal mode<br>
press <code>n</code> to go to next word<br>
press <code>.</code> to replay</p>
<h1 data-heading="In vs. Around">In vs. Around</h1>
<p><code>i</code> -> inner:  selects the content inside a delimiter, excluding the delimiter<br>
<code>a</code> -> around: select the content around a delimiter, including the delimiter</p>
<h2 data-heading="Examples:">Examples:</h2>
<p><code>di(</code> -> deletes everything inside the first <code>(</code><br>
<code>da(</code> -> deletes everything inside the first <code>(</code> including the <code>()</code><br>
<code>ci"</code> -> change in quotes </p>
<h1 data-heading="Substitute">Substitute</h1>
<p>use: <code>:%s/&#x3C;what-to-match>/&#x3C;what-to-sub-with/g</code> -> <code>g</code> changes everything globally<br>
use: <code>:%s/&#x3C;what-to-match>/&#x3C;what-to-sub-with/gc</code> -> <code>c</code> asks for confirmation each time<br>
if word is already highlighted with <code>*</code>, you can:<br>
use: <code>:%s//&#x3C;what-to-sub-with></code></p>
<h1 data-heading="Visually Highlight In Word">Visually Highlight In Word</h1>
<p>use: <code>v + i + w</code><br>
yank: <code>y</code><br>
paste: <code>p</code></p>
<h1 data-heading="Yank Inside Word vs. Yank Word">Yank Inside Word vs. Yank Word</h1>
<p>Accomplishes the same as above<br>
use: <code>y + i + w</code><br>
Caveat:  This allows yanking of the entire word, regardless of where cursor is.</p>
<p>use: <code>y</code> + <code>w</code><br>
Caveat: Yanks from the cursor to the end of the word</p>
<h1 data-heading="Yank Entire Line">Yank Entire Line</h1>
<p><code>yy</code> -> yanks entire line</p>
<h1 data-heading="Paste">Paste</h1>
<p><code>p</code> -> paste to the RIGHT of the cursor (whole line is pasted BELOW of current)<br>
<code>P</code> -> paste the the LEFT of the cursor (whole line is pasted ON TOP of current)</p>
<h1 data-heading="View Register">View Register</h1>
<p><code>:reg</code></p>
<h1 data-heading="Paste Register">Paste Register</h1>
<p><code>"&#x3C;reg#> + p</code> </p>
<h1 data-heading="Yank to Register">Yank to Register</h1>
<p><code>" + &#x3C;reg#> + y </code> --- <code>"7y</code> (yanks to 7th register)</p>
<h1 data-heading="Yank to global clipboard">Yank to global clipboard</h1>
<p>May not work on older vim versions, servers, or embedded systems due to this feature needing X11 libraries.<br>
Check the ":version" output for the flag <code>+clipboard</code> or <code>-clipboard</code>.  The former means clipboard support is present while the latter means your Vim does not contain clipboard support</p>
<p><code>+</code> special register to copy to global clipboard</p>
<p>uses actual plus: <code>"+y</code> -> allows copying out of vim</p>
<h1 data-heading="Visual Mode">Visual Mode</h1>
<p><code>v</code> -> Enter visual mode character-by-character<br>
<code>Ctrl + v</code> -> Enter visual mode block wise. You can just movement keys to highlight or just highlight up/down</p>
<h1 data-heading="Replace Mode">Replace Mode</h1>
<p><code>R</code> -> Enter replace mode</p>
<h1 data-heading="Macros">Macros</h1>
<p><code>q</code> -> starts recording<br>
<code>&#x3C;select_register_to_store></code> (for example:  <code>h</code>)<br>
<code>&#x3C;complete_keys</code><br>
<code>q</code> -> stops recording</p>
<p>use:  <code>@ + register</code><br>
use:  <code>5 + @ + register</code> -> replays it 5 times</p>
<h1 data-heading="Hex">Hex</h1>
<p>For debugging binary files or messing with memory dumps<br>
<code>:%!xxd</code> converts a file into a hex dump<br>
<code>:%xxd -r</code> converts a file back</p>
<h1 data-heading="Filter text through shell commands">Filter text through shell commands</h1>
<p>Enter Visual Mode (shift+v)<br>
high light text<br>
hit !(command)<br>
ex.<br>
!rev (reverses text)</p>
<h1 data-heading="Splat output of shell commands into buffer">Splat output of shell commands into buffer</h1>
<pre><code class="language-bash">:r!whoami
:r!date
</code></pre>
<hr>
<h1 data-heading="Vim top 25">Vim top 25</h1>

<!-- obsidian --><h1 data-heading="Set Relative Line Numbers in VIM">Set Relative Line Numbers in VIM</h1>
<pre><code class="language-bash">:set rnu
</code></pre>
<h1 data-heading="Set Highlight Search in VIM">Set Highlight Search in VIM</h1>
<pre><code class="language-bash">set hlsearch
</code></pre>
<h1 data-heading="Search &#x26; Reverse Search">Search &#x26; Reverse Search</h1>
<p><code>/</code><br>
<code>n</code> -> forward<br>
<code>N</code> -> backwards</p>
<p><code>?</code> -> search in reverse from cursor</p>
<h1 data-heading="Insert vs. Append vs. Insert Line">Insert vs. Append vs. Insert Line</h1>
<p><code>i</code> -> inserts and places cursor to the LEFT of the blinker<br>
<code>a</code> -> appends and places cursor to the RIGHT of the blinker<br>
<code>I</code> -> inserts and places cursor to the START OF THE LINE<br>
<code>A</code> -> appends and places cursor to the END OF THE LINE.<br>
<code>o</code> -> inserts new line BELOW current line<br>
<code>O</code> -> inserts new line ABOVE current line</p>
<h1 data-heading="True Start/End of Line">True Start/End of Line</h1>
<p><code>0</code> -> move to true <code>0</code> or start of line<br>
<code>$</code> -> move to true end of line</p>
<h1 data-heading="Word Movement">Word Movement</h1>
<p><code>w</code> -> move forwards to start of next word<br>
<code>b</code> -> move backwards to start of last word<br>
<code>e</code> -> move to the END of the word</p>
<h1 data-heading="Document Movement">Document Movement</h1>
<p><code>gg</code> -> moves to the top of the document<br>
<code>G</code> -> move to the last line of the document<br>
<code>M</code> -> move to the middle of the visible screen<br>
<code>zz</code> -> scrolls so that current line is in the middle</p>
<h1 data-heading="Delete &#x26; Un-do/Re-do">Delete &#x26; Un-do/Re-do</h1>
<p>"Deleting" is really cutting and <code>d</code>  usage placed that content in a register.<br>
<code>d</code> + <code>w</code> -> deletes word<br>
<code>u</code> -> undo<br>
<code>dd</code> -> deletes entire line<br>
<code>ctr</code> + <code>r</code> -> re-do (un-do's un-do)</p>
<h1 data-heading="Find">Find</h1>
<p><code>f</code> + <code>&#x3C;character</code> + <code>;</code> -> finds first occurrence of that character in that line and jumps to next<br>
<code>,</code> (in place of <code>;</code>) -> goes backward</p>
<h1 data-heading="Search for word under cursor">Search for word under cursor</h1>
<p>use:  <code>*</code><br>
lowercase <code>n</code> -> moves forward<br>
uppercase <code>n</code> -> move backward</p>
<h1 data-heading="Change In Word">Change In Word</h1>
<p>use: <code>c + i + w</code> -> replace with what you want<br>
go back to normal mode<br>
press <code>n</code> to go to next word<br>
press <code>.</code> to replay</p>
<h1 data-heading="In vs. Around">In vs. Around</h1>
<p><code>i</code> -> inner:  selects the content inside a delimiter, excluding the delimiter<br>
<code>a</code> -> around: select the content around a delimiter, including the delimiter</p>
<h2 data-heading="Examples:">Examples:</h2>
<p><code>di(</code> -> deletes everything inside the first <code>(</code><br>
<code>da(</code> -> deletes everything inside the first <code>(</code> including the <code>()</code><br>
<code>ci"</code> -> change in quotes </p>
<h1 data-heading="Substitute">Substitute</h1>
<p>use: <code>:%s/&#x3C;what-to-match>/&#x3C;what-to-sub-with/g</code> -> <code>g</code> changes everything globally<br>
use: <code>:%s/&#x3C;what-to-match>/&#x3C;what-to-sub-with/gc</code> -> <code>c</code> asks for confirmation each time<br>
if word is already highlighted with <code>*</code>, you can:<br>
use: <code>:%s//&#x3C;what-to-sub-with></code></p>
<h1 data-heading="Visually Highlight In Word">Visually Highlight In Word</h1>
<p>use: <code>v + i + w</code><br>
yank: <code>y</code><br>
paste: <code>p</code></p>
<h1 data-heading="Yank Inside Word vs. Yank Word">Yank Inside Word vs. Yank Word</h1>
<p>Accomplishes the same as above<br>
use: <code>y + i + w</code><br>
Caveat:  This allows yanking of the entire word, regardless of where cursor is.</p>
<p>use: <code>y</code> + <code>w</code><br>
Caveat: Yanks from the cursor to the end of the word</p>
<h1 data-heading="Yank Entire Line">Yank Entire Line</h1>
<p><code>yy</code> -> yanks entire line</p>
<h1 data-heading="Paste">Paste</h1>
<p><code>p</code> -> paste to the RIGHT of the cursor (whole line is pasted BELOW of current)<br>
<code>P</code> -> paste the the LEFT of the cursor (whole line is pasted ON TOP of current)</p>
<h1 data-heading="View Register">View Register</h1>
<p><code>:reg</code></p>
<h1 data-heading="Paste Register">Paste Register</h1>
<p><code>"&#x3C;reg#> + p</code> </p>
<h1 data-heading="Yank to Register">Yank to Register</h1>
<p><code>" + &#x3C;reg#> + y </code> --- <code>"7y</code> (yanks to 7th register)</p>
<h1 data-heading="Yank to global clipboard">Yank to global clipboard</h1>
<p>May not work on older vim versions, servers, or embedded systems due to this feature needing X11 libraries.<br>
Check the ":version" output for the flag <code>+clipboard</code> or <code>-clipboard</code>.  The former means clipboard support is present while the latter means your Vim does not contain clipboard support</p>
<p><code>+</code> special register to copy to global clipboard</p>
<p>uses actual plus: <code>"+y</code> -> allows copying out of vim</p>
<h1 data-heading="Visual Mode">Visual Mode</h1>
<p><code>v</code> -> Enter visual mode character-by-character<br>
<code>Ctrl + v</code> -> Enter visual mode block wise. You can just movement keys to highlight or just highlight up/down</p>
<h1 data-heading="Replace Mode">Replace Mode</h1>
<p><code>R</code> -> Enter replace mode</p>
<h1 data-heading="Macros">Macros</h1>
<p><code>q</code> -> starts recording<br>
<code>&#x3C;select_register_to_store></code> (for example:  <code>h</code>)<br>
<code>&#x3C;complete_keys</code><br>
<code>q</code> -> stops recording</p>
<p>use:  <code>@ + register</code><br>
use:  <code>5 + @ + register</code> -> replays it 5 times</p>
<h1 data-heading="Hex">Hex</h1>
<p>For debugging binary files or messing with memory dumps<br>
<code>:%!xxd</code> converts a file into a hex dump<br>
<code>:%xxd -r</code> converts a file back</p>
<h1 data-heading="Filter text through shell commands">Filter text through shell commands</h1>
<p>Enter Visual Mode (shift+v)<br>
high light text<br>
hit !(command)<br>
ex.<br>
!rev (reverses text)</p>
<h1 data-heading="Splat output of shell commands into buffer">Splat output of shell commands into buffer</h1>
<pre><code class="language-bash">:r!whoami
:r!date
</code></pre>
<hr>
<h1 data-heading="Vim top 25">Vim top 25</h1>

# | What | Keys / Command | Notes
-- | -- | -- | --
1 | Enter insert | i | before cursor
2 | Enter append | a | after cursor
3 | New line below | o | enters insert
4 | New line above | O | enters insert
5 | Undo | u |  
6 | Redo | Ctrl-r |  
7 | Repeat last change | . | huge leverage
8 | Move by words | w / b / e | next / back / end
9 | Start / end line | ^ / $ | ^ = first non-blank
10 | Top / bottom file | gg / G |  
11 | Half page scroll | Ctrl-d / Ctrl-u | down / up
12 | Search forward | /pattern | Enter to jump
13 | Next / prev match | n / N | direction-aware
14 | Search word under cursor | * / # | forward / backward
15 | Delete word | dw | motion form
16 | Delete line | dd | counts work: 5dd
17 | Delete to end of line | d$ (or D) |  
18 | Change word | ciw | delete word → insert
19 | Change to end of line | c$ (or C) |  
20 | Delete “clean word” | daw | includes separator space
21 | Yank line | yy | counts work: 3yy
22 | Paste after / before | p / P | linewise: below/above
23 | Visual select | v / V | char / line
24 | Indent / unindent | > / < | works in visual mode too
25 | Replace whole file | :%s/pat/repl/gc | c confirm; drop c for no prompts


