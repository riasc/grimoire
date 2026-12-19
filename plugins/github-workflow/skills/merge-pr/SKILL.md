---
name: merge-pr
description: Merge the current PR, clean up branches, and ensure the CHANGELOG is up to date. Use when the user asks to merge a PR, or says "merge-pr".
---

You merge the current PR, clean up branches, and ensure the CHANGELOG is up to date.

## NEVER MERGE WITHOUT THE OWNER'S GO-AHEAD — HARD RULE

**Do not merge, tag or release anything unless the repository owner has said so in that moment.** A green CI run, a "Ready to merge" review verdict, an earlier approval of a different PR, or a plan that ends in merging is not permission. This skill prepares and verifies the merge; the final `gh pr merge` happens only on an explicit instruction naming it. If in doubt, report the PR as ready and stop.

## NEVER ATTRIBUTE CLAUDE — HARD RULE

**No commit message, merge commit or comment you write may contain `Co-Authored-By: Claude ...` (or any Claude/Anthropic co-author line) or the "Generated with Claude Code" line.** A squash merge reuses the branch's commit message, so check it before merging and amend it on the branch if a trailer is there — once it is on `main` only a history rewrite removes it.

## Inputs

- **PR number**: Use `$ARGUMENTS` as the PR number. If empty, detect from the current branch using `gh pr view --json number`.

## Steps

### 0. Read the project profile

Read `.agents/project.md` (fall back to `AGENTS.md`, then `CLAUDE.md`) for the CI matrix, the merge strategy, and whether this project releases on demand or on every change.

### 1. Identify the PR

Determine the PR number from `$ARGUMENTS` or the current branch. Run `gh pr view <number> --json title,body,number,headRefName,labels,mergeable,mergeStateStatus` to get PR details including labels.

### 2. Check CI status

Run `gh pr checks <number>` and verify all checks pass. If the project runs a matrix, every cell must pass. If any check is failing or pending, report and stop.

### 3. Verify the review was posted

Confirm the combined review report exists as a comment on the PR (`gh api repos/{owner}/{repo}/issues/<number>/comments`). If the report is missing, stop and report — run `review-pr` first.

Then check **both** of these, because they can disagree:

- **The header verdict.** `## Review: Needs rework` or `## Review: Merge after fixes` means stop, whatever the individual marks say. The verdict is the reviewer's conclusion about the change as a whole, and an approach-level objection is carried there rather than at any one line.
- **The per-finding marks.** No finding may still read `❌ Open, blocking` or `⬜ Open, unresolved`.

Do not infer the verdict from the marks or the marks from the verdict. A report headed Ready to merge with a blocking mark left on it, or headed Needs rework with everything optional, is an inconsistent report: stop and say so rather than picking the half that permits the merge.

**Release PRs are the exception.** A PR carrying the `release` label that only promotes `## [Unreleased]` to a version heading needs no review comment: green CI is enough.

### 4. Verify CHANGELOG is updated

Read `CHANGELOG.md` and check whether the PR's changes are already documented under `## [Unreleased]`. The CHANGELOG entry should have been added during `review-pr`.

- If present, verify the entry accurately reflects the current diff and PR summary. If the changes have evolved since the entry was written, update it.
- If missing, stop and report — run `review-pr` first to add the CHANGELOG entry.
- If the entry needs minor corrections, update it, commit to the PR branch, and push.

### 5. Verify QC checklist is complete

Read the PR body and check that all QC checkboxes are marked as done (`- [x]`). If any are unchecked (`- [ ]`), report which items are incomplete and stop — do not merge. Run `review-pr` first to review and mark the automated QC items; the human review item must be checked by a human.

### 6. Check the squash message

A squash merge reuses the branch's commit message as the commit on `main`. Read it (`git log origin/main..<branch>`) and confirm it is the message that should land: imperative subject, no prefix, body on why, and **no Claude attribution trailer**. Fix it on the branch and force-push before merging, not after.

### 7. Merge the PR

Only with the owner's explicit go-ahead (see the hard rule above).

```
gh pr merge <number> --squash --delete-branch
```

Match the project's existing merge strategy — check whether past commits on `main` are squashes before assuming.

### 8. Update local main

Run `git checkout main && git pull`. Confirm the new commit is on `main` and that its message carries no attribution trailer.

### 9. Report

Confirm the merge is complete: PR number, the squashed commit sha, branch cleaned up, and CHANGELOG status. Say whether the merged change is still unreleased, and whether this project expects a release now or holds entries under `## [Unreleased]` until a consumer needs them.
