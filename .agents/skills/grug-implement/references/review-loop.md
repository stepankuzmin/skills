# Review loop

Run this loop on every code update. Skill, prompt, and script files count as code.

1. Write the brief once and reuse the exact text every round: only the diff range and the intent.
   - The intent states the goal and the behavior or limits the change must preserve. Leave out the chosen implementation, because naming a mechanism pre-approves what the reviewer should challenge.
   - Leave out caller lists, API facts, safety conclusions, and scope cuts.
2. Run grug-review in a fresh-context subagent on the exact diff you will report.
3. Block on the run, or end the turn saying only "review round N running". Send no results, drafts, or approval requests until it returns.
4. Handle findings you reject. Check each one against the user's stated intent and choices, including rulings in the PR's review threads, review bodies and comments (GraphQL `reviewThreads` for inline replies) and earlier sessions (the `recall` skill). Fix the ones they support and close the ones they rule out, without reporting either. Report a leftover rejection only when it has significant impact; close the rest yourself.
5. Fix the findings you accept and go back to step 2. Any edit reopens the loop.

A run with any rejected finding is not clean, even one you closed in step 4. A later run whose only findings are ones you already closed counts as clean. The loop ends on a clean run, and parsing or validation logic needs two clean runs in a row. Until then, do not report the work as ready for review, commit, or push. Name the clean run in your report.
