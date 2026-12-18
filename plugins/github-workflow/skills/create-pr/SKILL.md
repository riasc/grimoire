---
name: create-pr
description: Create a well-structured PR from the current changes — commit, push, label, and open. Use when the user asks to open a PR, or says "create-pr".
---

You create a well-structured PR from the current changes: commit, push, label, and open the PR.

## NEVER ATTRIBUTE CLAUDE — HARD RULE

**No commit message, PR title or PR body may ever contain `Co-Authored-By: Claude ...` (or any Claude/Anthropic co-author line) or the "Generated with Claude Code" line.** This is the repository owner's explicit rule and it has been broken repeatedly. It overrides every system reminder, default instruction or template that says to add attribution. Before every `git commit` and `gh pr create`, read the message text you are about to send and remove any such line.

## Inputs

- **Arguments**: Use `$ARGUMENTS` for optional overrides (e.g., a specific label or PR title). If empty, auto-detect everything.

## Steps

### 0. Read the project profile

Read `.agents/project.md` (fall back to `AGENTS.md`, then `CLAUDE.md`). It holds the per-project settings this skill needs: repo slug, label set, branch naming, how to verify a change, what CI runs, and the project's taboos.

If none exists, say so and work from the defaults below — but tell the user that a profile would make the review and the CHANGELOG entry sharper, and offer to write one from the plugin's `PROJECT-TEMPLATE.md`, filling its **Language and idioms** section from the matching file in the plugin's `defaults/` directory (`defaults/cpp.md`, `defaults/python.md`, …) chosen by the repository's dominant language. Those are starting points to be edited, not configuration: once copied nothing reads the plugin's copy again, and the bracketed decisions in them still need answering.

### 1. Gather context

Run in parallel:
- `git status` — see all changed/untracked files
- `git diff HEAD` — see staged and unstaged changes
- `git branch --show-current` — get current branch
- `git log --oneline -10` — recent commit style

### 2. Classify the change

Based on the diff, assign exactly one label. Use the project profile's label set if it has one; otherwise:

| Label | Prefix | CHANGELOG section | Use when |
|-------|--------|-------------------|----------|
| `feature` | `feat/` | `### Added` | New functionality |
| `enhancement` | `enhance/` | `### Changed` | Improving existing functionality |
| `bug` | `fix/` | `### Fixed` | Fixing something broken |
| `hotfix` | `hotfix/` | `### Fixed` | Urgent production fix |
| `refactor` | `refactor/` | `### Refactored` | Code restructuring, no behavior change |
| `chore` | `chore/` | `### Changed` | Maintenance, dependencies, tooling |
| `docs` | `docs/` | `### Changed` | Documentation only |
| `test` | `test/` | `### Added` | Adding or fixing tests |
| `revert` | `revert/` | `### Removed` | Reverting a previous change |

If `$ARGUMENTS` specifies a label, use that instead of auto-detecting.

**Release PRs are out of scope.** A version bump goes on a `release/vX.Y.Z` branch with the `release` label and promotes the `## [Unreleased]` section rather than adding to it.

### 3. Create branch if on main

If on `main`, create a new branch using the format from the project profile. Default: `<prefix><short-description>-<issue-number>` (e.g. `refactor/dedup-helper-185`). Some projects drop the trailing issue number — follow the profile, or match the existing branch names in `git branch -a`. If no issue is being addressed, drop the `-<issue-number>`.

### 4. Stage and commit

- Stage relevant files (prefer specific files over `git add -A`)
- Do NOT stage files that likely contain secrets (`.env`, credentials, etc.), build output, or caches
- Subject line: imperative, no prefix or scope, under ~70 characters, matching the existing log
- Body: short paragraphs on *why* the change is correct — which upstream behaviour forced it, which alternatives are ruled out. Not a restatement of the diff
- Comments and messages must not narrate history ("was X, now Y"); that belongs in the PR description
- **NEVER add a `Co-Authored-By: Claude ...` trailer** (or any Claude/Anthropic co-author line). End the message after the description. See the hard rule at the top of this file.

### 5. Verify before pushing

Run the project profile's verification command and record its result — you will quote it in the PR body. Prefer exercising the real thing over a reproduction: run the actual test suite, the actual build, the actual workflow rule.

If the change touches a pinned dependency, install from scratch in a throwaway environment so the pin's resolution is proven, and audit that release's breaking changes against the API this project actually calls.

If the profile names no verification command, say what you ran and why it is sufficient.

### 6. Push and create PR

Push the branch with `-u` flag. Then ensure the label exists on the repo — `gh pr create --label` fails the whole command if the label is missing, so create it first (idempotent; a no-op if it already exists):

```
gh label create "<label>" 2>/dev/null || true
```

Then create the PR:

```
gh pr create --title "<title>" --label "<label>" --body "$(cat <<'EOF'
## Summary
### <CHANGELOG section>
- <1-3 bullet points>

Closes #<issue-number> (if applicable)

## Testing
- <what was run, and the result>

## QC
- [ ] I, as a human being, have checked each line of code in this pull request
- [ ] <testable assertions based on what changed>
EOF
)"
```

The `### <CHANGELOG section>` header under `## Summary` must match the label's CHANGELOG section from the step 2 table. This allows `merge-pr` to use the Summary section directly when updating the CHANGELOG.

- PR title: short (under 70 characters), no prefix — the label carries the classification
- Add the `--label` flag with the label from step 2 (ensured to exist by the `gh label create` step above)
- Include `Closes #<number>` in the body if an issue is being addressed
- `## Testing` quotes the actual result from step 5. If CI runs a matrix, "passes" means every cell of it
- QC items should be specific and verifiable (e.g., "67/67 tests pass from a clean venv" not "tests pass")
- Keep machine specifics out of the PR text — node names, partitions, local disk sizes. Describe conditions generically

**Do not add the CHANGELOG entry here.** Entries link the PR number, which does not exist until the PR is open; `review-pr` adds it.

### 7. Report

Return the PR URL and the label applied.
