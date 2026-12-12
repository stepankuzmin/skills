---
name: grug-mode
description: Route a coding task through the grug pipeline and the principle skills. Use only when the user asks for grug mode by name.
---

# Grug mode

Match the task to a route, make each step a todo item, and run the named skill at each step. Mark a skipped step `skip: <reason>`. When no route matches exactly, name the nearest route in your reply and follow it.

## Routes

Before any route, when the user points to a Slack message as intent, read that message: turn the link's `p<digits>` into a ts (a dot before the last 6 digits), read the thread with `message_ts` set to the link's `thread_ts` (or that ts when there is none) and `oldest` one microsecond before that ts (`oldest` excludes its own ts), and confirm that exact message came back. Re-read when they link a newer one.

- **Question about code:** grug-explore (use the how or why skill when it fits), answer, stop.
- **Bug fix:** grug-explore, reproduce the failure, find the root cause, grug-implement, rerun the reproduction to prove the fix.
- **Feature or refactor:** grug-explore when the code is unfamiliar, grug-design when the change crosses a function boundary or has more than one sensible shape, then grug-implement.
- **Review:** grug-review.
- **Prepare existing PR for review:**
  1. Rebase on the base branch and drop what it already has. When commits cancel out or the base has some hunks, rebuild the branch as one net patch: `git diff <merge-base> <tip> -- . ':!<paths already on base>'`, then `git apply -3` on the base.
  2. Check every consumer of each changed shared unit (per `../grug-review/references/shared-changes.md`).
  3. grug-implement for the changes that review calls for.
  4. Propose one run of each changed runnable artifact through its existing dry-run path (e.g. a workflow's `dry-run` input). Report "not run" if the user declines.
  5. Update the PR title and body as in step 4 of Address review feedback.
- **Address review feedback:**
  1. Inventory every thread from GraphQL `reviewThreads` (with `isResolved`), plus top-level review bodies and issue comments. Each one is an item.
  2. Decide for each item whether it needs a change. Reply to a thread only when the user asks: draft the reply under its original comment and file:line, re-fetch the thread just before drafting or posting it, and redraft it if a later fix changes the code it describes. Follow a suggestion in full unless evidence shows harm. When a reviewer cites guideline files, audit every changed line against them.
  3. grug-implement.
  4. Check the PR body both ways: every claim matches the final code (including manual steps outside the repo), and every behavior change in the diff appears in the body. Repeat this check after each fix round. To edit, read the live title and body with `gh pr view --json title,body` just before `gh pr edit`, fix each wrong claim and add each missing behavior change, and leave the rest of the live text as it is, so edits other people made on GitHub survive. Keep every link, ticket line, and cc in the text you change, or say why each was dropped.
  5. Run the closing step. Edit the PR body before pushing, since a body edit right after a push starts a second run that cancels the first. Wait on CI with `gh pr checks <N> --watch --fail-fast` in a background call. Then triage red CI: first check whether the failing run was `cancelled` and superseded by a newer run; rerun only jobs whose failure doesn't touch the diff or whose step was `cancelled`.

grug-implement runs grug-cleanup itself.

**Closing step for every route that changes code:** the grug-review loop in `../grug-implement/references/review-loop.md`, with the brief built by `<skill-dir>/scripts/review-brief`, on the full branch diff against the PR's own base: `git diff $(git merge-base HEAD origin/<base>)`, where `<base>` is `gh pr view --json baseRefName -q .baseRefName`, or the default branch when the branch has no PR. That diff includes uncommitted changes. Exception: when the branch's commits at `<old-tip>` already passed a clean run, this session only added changes on top of them (`<old-tip>` is still an ancestor of `HEAD`), and the base did not move (`git merge-base HEAD origin/<base>` equals `git merge-base <old-tip> origin/<base>`), review `git diff <old-tip>` instead. A rebase onto a moved base, or any doubt, means the full diff. Before waiting on CI, predict from repo docs the result of every check your own edits decide (title, body, labels) and fix any that will fail.

## Principles

Before you apply a principle, read in full `../principle-<name>/SKILL.md` from this file. In your reply, name each principle that changed a decision and the decision it changed.

- **laziness-protocol:** refactoring, sizing a diff, or tempted to add abstractions or layers. Bias to deletion and the smallest change.
- **foundational-thinking:** before writing logic. Choose the core types and data structures first.
- **redesign-from-first-principles:** a new requirement in an existing design. Redesign as if it had been there from day one.
- **attack-the-premise:** two or more fixes sharing one premise failed the same gate. Question the premise instead of writing another fix.
- **subtract-before-you-add:** sequencing an addition, refactor, or rewrite. Remove dead weight first.
- **minimize-reader-load:** code that's hard to trace. Collapse one-caller wrappers, shrink hidden and mutable state.
- **outcome-oriented-execution:** a planned rewrite or migration. Converge on the target, don't keep throwaway compatibility states.
- **experience-first:** product, UX, or scope tradeoffs. Choose the user's result over implementation convenience.
- **exhaust-the-design-space:** a novel interaction or architecture with no precedent. Prototype 2-3 options and compare.
- **build-the-lever:** any non-trivial work. Build the script, codemod, or generator that does or proves it.
- **model-the-domain:** stateful logic, heavy branching, or a shape assumption repeated across files. Encode the domain in one structure.
- **boundary-discipline:** validation, error handling, or adapters. Guard at system boundaries, trust internal types.
- **type-system-discipline:** designing types or signatures. Make illegal states unrepresentable, parse external data at boundaries.
- **make-operations-idempotent:** commands or loops that run amid crashes and retries. Converge to the same end state.
- **migrate-callers-then-delete-legacy-apis:** a new internal API, or a renamed input or parameter, while old callers exist. Migrate and delete in one change. Callers means every invocation surface in the repo (workflow `uses:`, `gh workflow run -f`, scripts, docs). Search again after each rebase.
- **separate-before-serializing-shared-state:** concurrent writers to one file, branch, key, or object. Remove the sharing first.
- **prove-it-works:** before declaring done. Verify the real artifact, not a proxy.
- **fix-root-causes:** debugging. Reproduce first, trace each symptom to its cause.
- **sequence-verifiable-units:** multi-step work and stacked commits or PRs. End each small unit in a check.
- **test-behavior-not-implementation:** writing or keeping a test. Call the code as users do, assert a literal expected value.
- **guard-the-context-window:** large outputs, long files, fan-out. Route bulk to subagents, keep summaries.
- **never-block-on-the-human:** tempted to ask "should I do X?" on reversible work, or a required check is blocked by local state you can restore (sparse checkout, missing deps). Do it, run the check, and present the result.
- **LLM SDK code:** before editing code that calls an LLM SDK, load that SDK's skill when one is installed (claude-api for Anthropic in Claude Code), or read the SDK's docs.
- **encode-lessons-in-structure:** the same instruction a second time. Make it a lint, check, or script.
