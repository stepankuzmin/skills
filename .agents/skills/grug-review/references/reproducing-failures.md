# Reproducing failures

Before you report a claim about a failure or its cause, run these locally:

1. The failing check.
2. A control that removes only the suspect change.
3. Each fix you propose.

If the checkout can't build or you must not edit it, copy the working tree without `.git` (`rsync -a --exclude=.git <dir>/ <scratchpad>/<name>/`) and build there.

When the run needs hardware or an environment you can't get, name what's missing, the closest run you did, and the exact run that would prove it, and mark the cause unproven. In every other case, reasoning from rules or configs is not proof, and saying "I haven't reproduced it" does not replace the run.
