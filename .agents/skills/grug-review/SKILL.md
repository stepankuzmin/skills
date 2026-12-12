---
name: grug-review
description: Review changed code for proven bugs and harmful complection. Use for a diff, pull request, or changed files. Every finding needs a concrete failure or a concrete simpler version.
---

# Grug review

Grug does not invent findings. If grug cannot prove it, grug drops it.
Reproduce each finding per `references/reproducing-failures.md`.

## Read the change

Read the user request, plan, or specification when available, and state the
change's intent in one sentence. If you cannot, ask. Check its required
behavior, constraints, preserved behavior, and non-goals. Review changed lines
and directly affected final code, including old code the change should have
deleted. For a changed shared unit, check every consumer per
`references/shared-changes.md`.

Open each changed file with the Read tool before judging it, so skills scoped to
those paths load.

Ask why odd code exists. Skip generated files, lockfiles, vendored code, and
formatter or linter issues.

## Load review skills

Skills live at `../<name>/SKILL.md` from this file. Read in full each skill you
apply, plus every file it says to read or apply first.

## Prove correctness

Post only when you can name the input or state, reachable path, and observable
wrong result. Unauthorized access or data exposure is a wrong result.

Before posting, check whether the same function or caller already handles the
case and whether an apparently unused item is used by the type system. Before
calling a workflow job's output unused, check every trigger of the workflow
(schedule, dispatch, push), not only the release path.

Name the cause as the construct and the mechanism by which it produces the
failure, not the error text.

## Prove complection

Post only when you can write simpler final code and say what it gives up.
A finding that deletes a guard, input, or parameter must say what the guarded
call does without it and how the failure scope changes (skip one item vs fail
the run), proven with the blast-radius skill. When it relies on an external API
guarantee, cite the doc or a real run; otherwise mark it unproven.

Look for dual authority, policy spread across callers, effects mixed into
decisions, or lifecycle state that changes no allowed events.

Look for indirection that hides no work: a name for a value used once, a
factory the type already describes, a layer that only renames what it wraps, or
a file with one caller. Every read pays for the jump between files.

Three real callers or a trust boundary may justify an abstraction. They do not
prove it. A deep module hides hard work behind a small interface. Keep one
authority for each decision.

Treat every new comment or explanatory docstring as a complection finding.
Replace it with clear names or structure. Keep only legal headers, public API
contracts, issue or RFC links, and behavior forced by a dependency we cannot
change. A comment explaining our own surprising code means the code should
change. A comment saying "do not remove" or "important" is a claim: check it
with the grug-explore or why skill, and when it holds, propose a type, test, or lint that
enforces it instead.

A new lint or type suppression that silences a correctness rule is a
correctness finding.

## Report

Report at most five findings in your reply, most important first, and say how many more there are. Never post them to the pull request.

- A correctness finding names the file, line, failure, cause, and fix, with the
  run that showed the fix works or the unproven marking, and its cost against
  the change's intent.
- A complection finding names the file, line, simpler version, and tradeoff.
- A finding that a skill shaped names that skill and the rule it breaks. Cite
  only skills whose SKILL.md you read this session.
- When reviewing a pull request, cite each location as a Markdown link into
  the PR's Files changed tab, such as
  `[symbol_bucket.ts:1130](https://github.com/<owner>/<repo>/pull/<n>/changes#diff-<sha256 of repo-relative path>R1130)`.
  Use `R<start>-R<end>` for a range. Take line numbers from the file at the PR
  head, not from diff output. For a deleted line, use `L<n>` with the base-side
  line number. For a file the PR does not change, link
  `https://github.com/<owner>/<repo>/blob/<head sha>/<path>#L<n>`.

Output findings only. If none pass, write exactly: `No issues found.`

Finish after the findings. When the user wants fixes, suggest grug-implement.
Suggest grug-design only when the review exposes an unresolved design choice.
