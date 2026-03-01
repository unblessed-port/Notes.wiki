- Ensure machine has extglob to set
	- `shopt extglob`
	- `shopt -s extglob`

[[Basic Globbing]]

```bash
# Find everything that is NOT a text file
ls -1 files/!(*.txt)
files/bar.jpg
files/baz.jpg
files/foo.jpg

# Match foo or bar.txt
ls -1 files/+(foo|bar).txt
files/bar.txt
files/foo.txt
```

| Extglob Pattern | Meaning (Globbing) | Rough Regex Analog | Notes |
|----------------|-------------------|-------------------|-------|
| `?(p)` | Zero or one occurrence of `p` | `(p)?` | Optional match |
| `*(p)` | Zero or more occurrences of `p` | `(p)*` | Can match empty string |
| `+(p)` | One or more occurrences of `p` | `(p)+` | At least one required |
| `@(p)` | Exactly one occurrence of `p` | `(p)` | No repetition |
| `!(p)` | Anything except `p` | `(?!p).*` (very rough) | No clean regex equivalent |
