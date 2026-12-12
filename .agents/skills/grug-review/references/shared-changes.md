# Changing shared code

Applies to a shared action, workflow, script, or library.

1. Find every consumer yourself, including jobs, scripts, and docs that read what it writes or enforces (titles, labels, outputs).
   - Search the whole repo for its path or name, all files, not only workflows.
   - Run `gh search code` across the org for remote `uses:`.
   - An empty search counts only after the same query finds a known reference. Say how far an empty result reaches (default branches, indexed repos).
   - A subagent's word or a partial search does not clear a consumer.
2. Check each consumer's inputs against the change, and list the consumers in your report.
3. When consumers track a moving ref (an unversioned branch or tag), removing an output or fallback, or adding a failure mode, breaks them. Quote the repo's compatibility rule to the user, offer a new version, and state the merge order in each PR body.
