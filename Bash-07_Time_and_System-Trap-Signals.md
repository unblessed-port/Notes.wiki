
The **`trap`** command in Bash is used to specify actions to be taken when the shell receives specific signals, ensuring scripts can handle interruptions, errors, or exits gracefully.

There's a lot you can do here, so here's a start ...

```bash
help trap
trap -l
```

```bash
#!/usr/bin/env bash

cleanup(){
  echo cleanup function running
}

# Trap cleanup function to exit. cleanup is trapped to the exit signal.
# You can trap to multiple signals
# This says before bash quits, it will always run this code
trap cleanup EXIT

echo script starting
echo ...
echo script done

------------------------------------------
# Here you can see 'cleanup function running' printed at the very end because it was trapped to the exit signal
script starting
...
script done
cleanup function running
```

You can keep original exit codes or forcefully overwrite them in the function.