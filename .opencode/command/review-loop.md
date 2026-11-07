---
description: One maker-checker review round for a narrow reference-completeness change
---

Run one review round on the current diff. Stop if the change is not a narrow reference-completeness task.

## Select

Enter only if both hold:

1. The change renames, removes, or re-pins an identifier referenced outside the changed files.
2. `git grep -l <identifier>` returns at least one hit outside the diff.

Otherwise report "not a review-loop task" and stop.

## Build the payload

1. `git diff HEAD` for the diff.
2. `git grep -n -- <old-value>` for stale references. Exclude generated catalogs and historical docs.
3. For each stale code file, list its exported names, then `git grep -n` each name and imports of the module. For config files, grep code for the file path. Skip docs and test files; a test is its own reader.
4. Run the focused checks and include the result.

## Review

Dispatch `fast` (read-only) with the task, diff, stale references, import edges, and check results. Tell it not to search or read other files.

Rule:

- BLOCKING: a test, assertion, or runtime read depends on the occurrence, so leaving it stale causes a failing check or wrong runtime behavior. Name the dependent reader.
- NON-BLOCKING: nothing reads it. Docs, changelog, README, CI echo, and deployment manifests with no reader are non-blocking by definition.
- A second config pin is blocking only if the task says the default tracks the tier, or a test asserts equality. Otherwise it is a follow-up, not a blocker.
- If the reviewer cannot name the reader, the occurrence is non-blocking.

## Decide

- No blocking items: accept.
- Blocking items with a named reader: one revision (`medium`), limited to the named files. Re-run the focused checks. Do not start a second review.
- A blocking item that is a scope decision (for example, a separate default): escalate to the user. Do not auto-revise.

## Report

List blocking items, non-blocking items, files changed, checks, and cost. Stop after one review round and one revision.

## Limits

- The reviewer is read-only and does not search.
- The orchestrator builds the payload.
- Kill switch: if the user says "advisory only," report the verdicts without revising.
