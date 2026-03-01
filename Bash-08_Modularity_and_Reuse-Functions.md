* Think of functions as "Mini Programs" - instead of calling an outside program to do something, you can just have the program inside the bash script.

# 1. Basic Syntax

```bash
fuction_name() {
	<commands>
}

# Single line version (note the required semi-colon)
function_name () { commands; }
```

- Variables set in functions are global.
- Below, when `name=$1' it overwrites `$name` below it.
	- It doesn't technically matter here because it's supposed to be the same
- Fix:  Use `local` keyword before the variable to tell bash you don't want that to exist outside this function. Prevents pollution of global namespace.

```bash
#!/usr/bin/env bash

greet() {
	local name=$1
	echo "hello $name"
}

for name in "$@"; do
	greet "$name"
done
```

- Another method to ensuring your variables stay local is not use regular parentheses `()` instead of curly brackets `{}`
- This forces the function to run in its own subshell "this function should always run in its own world, don't ever let it modify anything in the global scope at all"

```bash
#!/usr/bin/env bash

greet() (
	name=$1
	echo "hello $name"
)

for name in "$@"; do
	greet "$name"
done
```

| Feature / Behavior                        | `{ ...; }` Function     | `( ... )` Subshell Function |
| ----------------------------------------- | ----------------------- | --------------------------- |
| Shell process                             | Same shell              | New (child) shell           |
| Variable scope                            | Shared with caller      | Isolated from caller        |
| `local` keyword                           | Required for isolation  | Not needed                  |
| Variable changes persist                  | Yes                     | No                          |
| Can change directory (`cd`)               | Yes                     | No                          |
| Can modify shell options (`set`, `shopt`) | Yes                     | No                          |
| Can set traps                             | Yes                     | No                          |
| Performance                               | Faster                  | Slower (process spawn)      |
| Side effects                              | Persistent              | Discarded on exit           |
| Typical use                               | Reusable logic, scripts | Isolation, safety blocks    |
| Common pitfall                            | Forgetting `local`      | Assuming state carries over |
