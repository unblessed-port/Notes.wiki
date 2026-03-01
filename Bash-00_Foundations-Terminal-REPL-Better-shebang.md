- - -
# 1. REPL

read eval print loop

Terminal runs an instance of bash.
Bash is a program and it's the shell.
The shell is the thing that waits for my commands
Other programs can be REPL's
# 2. BASH and where it is

* Does not exist in vacuum
* It's always in a directory somewhere
# Better shebang

#!/bin/bash assumes bash is located at: /bin/bash

If you use `#!/usr/bin/env bash` then the `env` utility is used to locate Bash by searching through the system's PATH environment variable.

```bash
#!/usr/bin/env bash
```