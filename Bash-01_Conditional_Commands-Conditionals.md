<!-- obsidian --><h1 data-heading="Core Idea">Core Idea</h1>
<p>Bash does <strong>not</strong> use booleans.<br>
It evaluates <strong>command success (0)</strong> or <strong>failure (non-zero)</strong>.</p>
<p><code>[[ ... ]]</code> → <em>conditional command</em></p>
<pre><code class="language-lua">Strings → [[ ... ]]
Numbers → (( ... ))
Commands → if command; then
</code></pre>
<h1 data-heading="1. Basic Conditional Operators">1. Basic Conditional Operators</h1>

| Operator | Name              | Evaluates              | Example                        | Common Use             |
| -------- | ----------------- | ---------------------- | ------------------------------ | ---------------------- |
| `==`     | string equal      | strings are identical  | `[[ "$proto" == "tcp" ]]`      | protocol / mode checks |
| `!=`     | string not equal  | strings differ         | `[[ "$mode" != "passive" ]]`   | option gating          |
| `-n`     | non-empty string  | length > 0             | `[[ -n "$target" ]]`           | required input         |
| `-z`     | empty string      | length = 0             | `[[ -z "$iface" ]]`            | apply defaults         |
| `>`      | string greater    | lexicographic compare  | `[[ "$b" > "$a" ]]`            | avoid for numbers      |
| `<`      | string less       | lexicographic compare  | `[[ "$a" < "$b" ]]`            | ordering strings       |
| `=~`     | regex match       | pattern matches string | `[[ "$ip" =~ ^10\. ]]`         | IP classification      |
| `-eq`    | numeric equal     | numbers equal          | `[[ "$port" -eq 443 ]]`        | port checks            |
| `-ne`    | numeric not equal | numbers differ         | `[[ "$port" -ne 22 ]]`         | SSH exclusion          |
| `-gt`    | numeric greater   | left > right           | `[[ "$ttl" -gt 64 ]]`          | heuristic tests        |
| `-lt`    | numeric less      | left < right           | `[[ "$ttl" -lt 32 ]]`          | anomaly checks         |
| `&&`     | logical AND       | both true              | `[[ -n "$ip" && -n "$port" ]]` | compound validation    |
| `\|\|`   | logical OR        | either true            | `[[ "$a" == "x" \|\| "$b" == "y" ]]` | fallback / branching |
| `!`      | logical NOT       | negates result         | `[[ ! -f vars.env ]]`          | fail-fast checks       |

## 1.1 Command-as-Conditional

| Pattern             | Meaning              | Example                      |
| ------------------- | -------------------- | ---------------------------- |
| `if command; then`  | command succeeded    | `if ping -c 1 "$host"; then` |
| `while command; do` | repeat while success | `while nc -z "$ip" 80; do`   |

## 1.2 Arithmetic

| Syntax         | Meaning            | Example             |
| -------------- | ------------------ | ------------------- |
| `(( a > b ))`  | numeric comparison | `(( ttl < 64 ))`    |
| `(( a == b ))` | numeric equality   | `(( port == 443 ))` |

<h2 data-heading="1.3 Basic Example">1.3 Basic Example</h2>
<pre><code class="language-bash">#!/usr/bin/env bash

a=2
b=2

if [[ $a == $b ]]; then
	echo "a and b are the same"
fi

c=2
d=3

if [[ $c != $d]]; then
	echo "c and d are NOT the same"
fi

# Conditionals can check for almost anything

if [[ -f file.txt ]]; then
	echo 'file.txt exists and is a file'
fi
</code></pre>
<h1 data-heading="2. String Tests (Input / State)">2. String Tests (Input / State)</h1>
<pre><code class="language-bash">[[ -n "$target" ]]        # -n : string length > 0 (non-empty)
[[ -z "$iface" ]]         # -z : string length == 0 (empty)
[[ "$proto" == "tcp" ]]   # == : strings are equal
[[ "$mode" != "passive" ]]# != : strings are NOT equal
</code></pre>
<p><strong>What these evaluate</strong>:</p>
<ul>
<li><code>-n</code> → “Does this variable contain <em>anything</em>?”</li>
<li><code>-z</code> → “Is this variable <em>empty</em>?”</li>
<li><code>==</code> → “Do these two strings match exactly?”</li>
<li><code>!=</code> → “Are these two strings different?”</li>
</ul>
<p><strong>Cyber uses</strong></p>
<ul>
<li>required targets or interfaces</li>
<li>protocol / mode selection</li>
<li>operator input validation</li>
</ul>
<h1 data-heading="3. Pattern Matching">3. Pattern Matching</h1>
<pre><code class="language-bash">[[ "$scope" == */* ]]     # glob match: string contains '/'
[[ "$host" == *.local ]] # glob match: ends with '.local'
[[ "$file" == *.pcap ]]  # glob match: ends with '.pcap'
</code></pre>
<p><strong>What this evaluates</strong></p>
<ul>
<li><code>== pattern</code> → string matches a <strong>glob pattern</strong></li>
<li><code>*</code> → wildcard (any characters)</li>
</ul>
<p><strong>Cyber uses</strong></p>
<ul>
<li>detect CIDR vs single IP</li>
<li>identify local/mDNS hosts</li>
<li>classify capture files</li>
</ul>
<h1 data-heading="4. Numeric Testing">4. Numeric Testing</h1>
<pre><code class="language-bash">[[ "$port" -eq 443 ]]     # -eq : numbers are equal
[[ "$port" -ne 22 ]]      # -ne : numbers are NOT equal
[[ "$port" -gt 1024 ]]    # -gt : greater than
[[ "$ttl"  -lt 64 ]]      # -lt : less than
</code></pre>
<p><strong>What these evaluate</strong></p>
<ul>
<li><code>-eq</code> → numeric equality</li>
<li><code>-ne</code> → numeric inequality</li>
<li><code>-gt</code> → greater than</li>
<li><code>-lt</code> → less than</li>
</ul>
<p><strong>Cyber uses</strong></p>
<ul>
<li>HTTPS vs HTTP detection</li>
<li>privileged vs high ports</li>
<li>TTL / hop-count heuristics</li>
</ul>
<h1 data-heading="5. Command Success">5. Command Success</h1>
<pre><code class="language-bash">if ping -c 1 "$host"; then
if nmap -sn "$scope"; then
if curl -I "$url"; then
if traceroute "$host"; then
</code></pre>
<p><strong>What this evaluates</strong></p>
<ul>
<li>Exit status of the command
<ul>
<li><code>0</code> → success → condition is <em>true</em></li>
<li>non-zero → failure → condition is <em>false</em></li>
</ul>
</li>
</ul>
<p><strong>Cyber uses</strong></p>
<ul>
<li>host reachability</li>
<li>service availability</li>
<li>path discovery</li>
<li>gating recon stages</li>
</ul>
<h1 data-heading="6. File Tests (Playbooks / Tooling)">6. File Tests (Playbooks / Tooling)</h1>
<pre><code class="language-bash">[[ -f vars.env ]]         # -f : regular file exists
[[ -x ./scanner.sh ]]    # -x : file is executable
[[ -d /sys/class/net ]]  # -d : directory exists
</code></pre>
<p><strong>What these evaluate</strong></p>
<ul>
<li><code>-f</code> → file exists and is a regular file</li>
<li><code>-x</code> → file exists and is executable</li>
<li><code>-d</code> → directory exists</li>
</ul>
<p><strong>Cyber uses</strong></p>
<ul>
<li>playbook validation</li>
<li>toolchain readiness</li>
<li>environment sanity checks</li>
</ul>
<h1 data-heading="7. Logical Operators">7. Logical Operators</h1>
<pre><code class="language-bash">[[ -n "$target" &#x26;&#x26; -n "$port" ]]   # &#x26;&#x26; : both conditions must be true
[[ "$port" == 80 || "$port" == 443 ]] # || : either condition may be true
</code></pre>
<p><strong>What these evaluate</strong></p>
<ul>
<li><code>&#x26;&#x26;</code> → logical AND</li>
<li><code>||</code> → logical OR</li>
</ul>
<p><strong>Cyber uses</strong></p>
<ul>
<li>compound validation</li>
<li>protocol branching</li>
<li>safety checks</li>
</ul>
<h1 data-heading="8. Conditional Evaluation">8. Conditional Evaluation</h1>
<pre><code class="language-lua">                 ┌─────────────────────────┐
                 │         Operator        │
                 └─────────────┬───────────┘
                               │
                               ▼
                      ┌─────────────────┐
                      │ [[ CONDITION ]] │
                      │  (-n, -z, -eq)  │
                      └───────┬─────────┘
                              │
               ┌──────────────┴──────────────┐
               │                             │
        SUCCESS (0)                    FAILURE (!=0)
               │                             │
               ▼                             ▼
   ┌─────────────────────┐       ┌─────────────────────┐
   │  Continue Recon     │       │  Retry / Abort       │
   │  (scan, probe, etc)│       │  (re-prompt / exit)  │
   └───────────┬─────────┘       └───────────┬─────────┘
               │                               │
               ▼                               │
      ┌──────────────────────┐                │
      │   Next Recon Stage   │◄───────────────┘
      └──────────────────────┘
</code></pre>