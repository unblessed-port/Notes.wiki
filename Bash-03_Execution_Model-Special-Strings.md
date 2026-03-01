<!-- obsidian --><pre><code class="language-bash">echo hello
hello

# Single quotes prevent expansion of variables!
echo 'hello'
hello

# Single quotes prevent expansion of variables!
'hello $USER'
hello $USER

# Double quotes expand expansions
echo "hello $USER"
hello arthur
</code></pre>
<p>Special characters can be expanded with <code>-e</code> on <code>echo</code> but we can also just do it in bash.</p>
<p><code>$</code> lets bash interpret escape sequences. Examples:</p>

Escape | Meaning
-- | --
\n | newline
\t | tab
\\ | backslash
\' | single quote
\x41 | hex byte (A)
\u263A | Unicode


<p>The <code>$</code> <strong>only</strong> has meaning <em>when immediately before single quotes</em>.</p>
<pre><code class="language-bash"># This just prints the literal string
echo "hello\t$USER"
hello\tarthur

# This tells echo to read a backslash tab and turn it into a tab character!
echo -e "hello\t$USER"
hello	arthur

# $ means expand special characters
echo $'hello\t$USER'
hello	$USER

# You can't actually print hello and interpret $USER this way, you need either echo -e or printf

# You can also new line
echo $'foo\nbar'
foo
bar

# or tab vertically
echo $'foo\vbar\vbaz'
foo
   bar
      baz
</code></pre>