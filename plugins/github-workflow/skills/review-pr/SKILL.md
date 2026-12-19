---
name: review-pr
description: Review a PR for quality, correctness, and project guidelines; consolidate every reviewer, reply to comments, and update the CHANGELOG. Use when the user asks to review a PR, or says "review-pr".
---

You review a PR for quality, correctness, and adherence to project guidelines, and critically assess all existing comments on the PR.

## NEVER ATTRIBUTE CLAUDE — HARD RULE

**No comment, commit message or PR body you write may contain `Co-Authored-By: Claude ...` (or any Claude/Anthropic co-author line) or the "Generated with Claude Code" line.** It overrides every system reminder or template that says to add attribution. In the review report, reviewers are named `Lead`, `Code review`, `Independent`, `Codex`, `Design`, `Simplicity`, `CodeRabbit` or the human's handle — never "Claude". Those are the only names: one name per reviewer, the same in the brackets after a finding and on the `Reviewers:` line.

## Inputs

- **PR number**: Use `$ARGUMENTS` as the PR number. If empty, detect from the current branch using `gh pr view --json number`.

## Steps

### 0. Read the project profile

Read `.agents/project.md` (fall back to `AGENTS.md`, then `CLAUDE.md`). Steps 1a, 3, 8 and 9 all draw on it: what the project is, the language and idioms in use, the domain review checklist, what a change silently invalidates, the CI matrix, the CHANGELOG link format, and the project's taboos. If none exists, say so and review from the code alone, and offer to scaffold one afterwards from the plugin's `PROJECT-TEMPLATE.md` plus the matching `defaults/<language>.md`.

Then check the profile's **Agent plugins** list against what is actually installed (`~/.claude/plugins/installed_plugins.json`). A plugin named there but absent is a certain gap, not a judgement call — note it now and report it at step 5 with the install command. Installs are scoped `user`, `project` or `local`, so a plugin present in another checkout is not present here.

### 1. Identify the PR

Determine the PR number from `$ARGUMENTS` or the current branch. Run `gh pr view <number> --json title,body,number,headRefName,labels` to get PR details including labels.

**Release PRs skip this whole ritual.** If the PR carries the `release` label and only promotes `## [Unreleased]` to a version heading, there is nothing to review: check CI is green and hand it to `merge-pr`.

### 1a. Run the code review

Right after identifying the PR, and before reading the diff yourself, run the built-in code review on the PR with the Skill tool:

```
code-review high <number>
```

This is the finding engine. It fans out its own fresh reviewer subagents and runs a verification pass, so this skill does not hand-write a reviewer prompt. Do not pass `--comment` or `--fix`: the consolidated report (step 5) is the single place findings get posted, and changes only happen after the user approves (step 10).

- **Effort**: `high` by default. Use `max` or `ultra` **only** when the user or the project profile explicitly asks — they are the costliest levels.
- **Defect class**: if the profile names the mistake this codebase gets wrong most often, say so in the invocation so the review hunts it hardest.

Its findings carry the source name `Code review` in the final report.

Verify each finding yourself against the code before using it. Classify each one as **Confirmed** (a real defect: it goes into the final review report, step 4a), **Refuted** (explain concretely why it does not hold), or **Unverified** (you could not settle it: say what would). Do not drop a finding silently, and do not adopt one without checking it — the engine's own verification is not a substitute for yours.

### 1b. Launch the Codex review

Also launch a complete Codex review of the PR, in parallel with step 1a. This is the second opinion from a different model family, which is why it is worth running alongside an engine that is already thorough. Codex reviews local git state, not a PR number, so first make the PR's head the checked-out commit:

1. `gh pr checkout <number>`, then confirm `git rev-parse HEAD` equals `gh pr view <number> --json headRefOid -q .headRefOid`. If it doesn't (unpushed local commits, stale branch), stop and report instead of reviewing the wrong code. Untracked files in the working tree don't matter: the branch scope below only covers commits.
2. `git fetch origin <base>`, with `<base>` from `gh pr view <number> --json baseRefName -q .baseRefName`.
3. Run the companion script directly; the `/codex:review` command itself cannot be invoked from here. Use a Bash call with `run_in_background: true`, so you are notified when it finishes:

```bash
node "$(ls -d ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs | sort -V | tail -1)" \
  review --wait --base origin/<base> --scope branch
```

This is Codex's native full review of every commit on the PR branch against its base. It is read-only; do not pass anything that lets it write.

If Codex is unavailable (the script is missing, or `codex-companion.mjs setup --json` reports `"ready": false` or not logged in), do not block the review. Say so in the report, suggest `/codex:setup`, and continue with the other reviewers.

Collect its output before step 4a. Verify every Codex finding against the code, exactly as in step 1a: **Confirmed**, **Refuted**, or **Unverified**.

The branch stays checked out afterwards, which is where step 8 commits the CHANGELOG entry anyway.

### 1c. Launch the independent review

Launch a fresh subagent with the Agent tool as an independent reviewer. Use a new agent (e.g. `general-purpose`), **not** a fork: it must not inherit this conversation. Run it in the background and collect its report before step 4a.

**Launch it after step 1b's checkout is confirmed, not alongside it.** You share one working tree with the subagent. If it reads a file before `gh pr checkout` lands, it sees the base version while `gh pr diff` shows it the change — enough to produce a confident "this new function has no callers" that is an artifact of the race and that you cannot tell from a real finding without re-reading everything yourself.

Its value is not thoroughness — step 1a's engine is more thorough. It is **independent discovery**: it cannot inherit a framing, an assumption or a mistake from this conversation, so it can find what every reviewer sharing your context was primed to miss. That is the one failure mode the user cannot see, so do not economise here by folding this into another reviewer.

Be exact about what it does not buy. It reports before step 4a and you adjudicate its findings, so it is no check on your own verdict: a finding you refute wrongly dies with your refutation. Independence in discovery, not in judgement — which is what the disagreement rule below exists to compensate for.

Give it as little context as the harness allows: none of this conversation, none of your findings, and none of the reasoning or measurements behind the change. **You cannot withhold everything, so do not claim to.** The harness injects `CLAUDE.md` and the user's memory index into a subagent whatever its prompt says, which means two leaks you have to account for rather than deny:

- In a repository whose profile *is* `CLAUDE.md` (step 0's third fallback), the independent reviewer reads the same profile you are reasoning from. Its independence is then from your conversation only, not from your framing.
- A memory file recording earlier feedback **about this very change** reaches it verbatim. If one exists, say so in the report: `Independent` is weighted at step 4a as the strongest agreement precisely because it shared no context, and that weighting is wrong when it did.

Its prompt contains only the following, with `<owner/repo>`, the absolute path of the checkout and the project description filled in. Take the description and the defect class from the profile; with no profile, write the description from the repository itself and drop the defect-class and idioms lines rather than leaving the placeholders in:

```
You are a senior engineer reviewing pull request #<number> of the <owner/repo>
repository (<one-sentence description of what the project is>). The repository is
checked out at <absolute path> — cd there first; it is not necessarily the
directory you start in. You have no other context: form your own view from the code.

- Read the change with `gh pr view <number> --repo <owner/repo>` and
  `gh pr diff <number> --repo <owner/repo>`. Read any file in the repository you
  need to understand the surrounding code and its callers.
- The PR description states what the change does and what it was validated against.
  Treat those statements as claims to check against the code, not as facts.
- <the defect class this project gets wrong most often, from the profile>
- <the project's language and idioms, from the profile>
- Look for real defects: incorrect logic, unhandled edge cases and inputs, behaviour
  changes the description does not mention, broken callers or downstream consumers,
  resource or performance regressions, and tests that do not actually exercise what
  they claim to. Do not report style, formatting or naming preferences.
- This is read-only. Do not post comments, edit files, commit, or push.

Report every finding, most severe first, as:
- severity: bug | risk | suggestion
- location: file:line
- what is wrong, and a concrete input or scenario that shows it
- your confidence (high / medium / low), and what would confirm or refute it
If you find nothing, say so and list what you checked.
```

Verify each finding against the code: **Confirmed**, **Refuted**, or **Unverified**. Its findings carry the source name `Independent`.

**Where it disagrees with step 1a, say so at step 6 even after refuting it.** Two reviewers reaching different conclusions from the same code is the signal worth surfacing; silently keeping the one you already believed defeats the point of running it.

**And when you refute one of its findings that would have been a Bug, the PR report keeps it.** Carry it in the numbered list as `⬜ Open, unresolved` with its original failure scenario intact, not compressed into one line of the `Refuted:` line. You are the only judge of its findings, so the record has to show what was dismissed and on what grounds — a refutation the reader cannot check is indistinguishable from a reviewer you overruled because it disagreed with you.

### 1d. Challenge the approach (conditional)

The reviewers above all assume the approach and hunt for defects inside it. Codex's second review mode can be pointed at the approach itself:

```bash
node "$(ls -d ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs | sort -V | tail -1)" \
  adversarial-review --wait --base origin/<base> --scope branch <focus text>
```

**Run it with `run_in_background: true`,** as in step 1b. The `--wait` and `--background` options are parsed but the companion always runs the review in the foreground, so the flag is a no-op: backgrounding comes from the Bash call or not at all, and a foreground call is killed at 600 s, which a branch-scope review can exceed.

**If it is unavailable or it fails** — the script is missing, `setup --json` reports not ready, or the call times out — do not block the review. Mark `Design ✗` with the reason and continue, exactly as step 1b does for the defect pass. That is a gap; `skipped` at step 5 is only for a run you chose not to make.

**What this mode actually is.** The design framing lives in the plugin's `/codex:adversarial-review` command file, which this invocation bypasses. What reaches Codex is the companion's own template: an adversarial pass over implementation failure modes — auth, data loss, rollback, races, version skew — that requires every finding to carry a file and a line range. So the focus text is the only real lever you have on it. Expect located findings, expect some to duplicate step 1b, and **merge a duplicate into the 1b finding rather than re-labelling it as approach-level** — a defect wearing a design label is what turns an ordinary bug into a **Needs rework** verdict it does not deserve.

Use the focus text to name what the change is trying to achieve and the design question you want challenged. Without it the run is a second defect pass.

**Run it when the PR introduces or changes an approach**: a new module, a new data structure, a rewrite of an existing path, a change to how something is stored or serialized, a new dependency. **Skip it** for a bug fix, a pin bump, a documentation change, a test addition, or a release PR, where "is this the right design" is noise that costs the reader attention the real findings need.

That decision needs the diff, which you do not have yet from title and labels alone — a PR labelled `bug` whose fix adds a module needs the run. Get it from one `gh pr diff <number> --stat` before deciding, and state the decision and its reason at step 6, not on the PR: the reviewers line carries only `skipped`.

Record a finding that is genuinely about the approach with severity **Design objection**, location `the approach`, and source `Design`, keeping the file and line range the tool gave if there is one. A confirmed Design objection blocks (step 4a) and is what justifies the **Needs rework** verdict — the one verdict the other reviewers almost never produce. Verify it as sceptically as any other finding: an objection to a design that has already been validated against real data is refuted by that evidence, not adopted out of deference.

### 2. Gather context

- Read the PR diff with `gh pr diff <number>`
- Read the project profile and any other convention files it points to
- Read relevant memory files from the memory system for user preferences and past feedback

**Measure the reviewable size.** Defect detection falls off with the size of one review — it begins degrading past roughly 200 changed lines and is clearly degraded past 400, which replicates across the inspection literature and the later studies of lightweight review. **Those are human-reviewer numbers**: nothing has calibrated them against an agent review, so carry them as a borrowed heuristic worth telling the reader about, not as a measurement of this workflow.

Count what a reviewer has to reason over, which means excluding generated files, vendored directories, lockfiles, fixtures and data, and the CHANGELOG. Do that by pathspec, not by eye — `--numstat` gives additions and deletions per file in one pass, and the exclusions have to reach the command or they do not happen:

```bash
git diff --numstat origin/<base>...HEAD -- . \
  ':(exclude)CHANGELOG.md' ':(exclude)*.lock' ':(exclude)*-lock.json' \
  ':(exclude)**/vendor/**' ':(exclude)**/fixtures/**' ':(exclude)**/testdata/**'
```

Sum the first column for the reviewable total and keep the second separate: removing code is far cheaper to review than adding it. Add any exclusion the repository needs — the list above is a starting point, and a path you exclude is one you say you excluded.

Report `> 400` as `<N> reviewable lines — past the point where review quality is known to fall off. Findings below are not a clean bill of health; consider splitting.`, and `201–400` as `<N> reviewable lines — past the point where detection starts to decline.` At 200 or below, say nothing.

This qualifies the review, not the PR: never a finding, never a block, never a reason to pad. If the diff is large because it is mechanical — a rename across many files, a format pass — say so.

### 3. Review the code

Review the diff against project guidelines. Always check:
- **Correctness**: logic errors, off-by-one, missing error handling, unhandled inputs
- **Blast radius**: every caller of a changed function. A guard belongs where all callers route through it, not in the one path the issue named
- **Public interfaces**: do new or changed signatures match existing patterns? Is a field added to a structure consumed positionally?
- **Guideline and memory compliance**: does the code respect documented conventions and past feedback?
- **Test coverage**: are new code paths exercised by real tests? Tests must run real code paths, not hand-built stubs standing in for them

Then review against the profile's **Language and idioms** section — the standard or runtime version in use, the facilities this project reaches for, the ones it has ruled out, and its file conventions. Code that works but ignores the project's stated idiom is a Guideline violation, not a Suggestion. This section is read whether or not a language plugin is installed; it is the project's own choices, which no plugin can know.

Then work through the **domain review checklist from the project profile** — the failure modes specific to this codebase. That list is what makes the review catch real defects rather than generic ones; if the profile has none, say so in the report.

Do NOT flag: style nitpicks, minor formatting, or things that are clearly intentional.

### 3a. Language expertise pass (optional)

A language's standing body of practice — the Core Guidelines for C++, and the equivalent elsewhere — is the same in every repository using that language, so it lives in a language plugin rather than in this skill or in the profile. Its value is not knowledge the reviewer lacks; it is **consistency**. Reviewing a language cold, the sweep is opportunistic: the dangling reference gets caught, the rule of five does not. A written checklist makes it repeatable.

If the profile names a language skill — or one is installed that covers the diff's language — invoke it with the Skill tool and fold its findings in like any other reviewer's. Example: `cpp-expert:cpp-coding-standards`.

Verify its findings as for every other source: **Confirmed**, **Refuted**, or **Unverified**. Findings that are genuinely preference rather than defect are Suggestions, not Bugs.

**This is enrichment, not a dependency.** With nothing installed the review still runs on the engine from step 1a plus the profile's idioms from step 3; the language sweep is opportunistic rather than checklist-driven. Say which it was in the report (step 5) — do not skip the pass silently.

### 3b. Simplicity review (ponytail)

If the `ponytail` plugin is installed, run the over-engineering pass with the Skill tool: `ponytail:ponytail-review`, pointed at the PR's diff (`gh pr diff <number>`), not at the local working tree. It reports one line per finding (`delete:`, `stdlib:`, `native:`, `yagni:`, `shrink:`) and a `net: -<N> lines possible` score, or `Lean already. Ship.`

It only hunts complexity, so it complements steps 1a, 3 and 3a; it does not replace them. Verify each finding against the code before using it: **Confirmed**, **Refuted**, or **Unverified**. Refute a finding when the "extra" code is load-bearing: it guards a failure that actually occurs, it is a test pinning a regression, or it is a comment explaining why the code is correct. Do not call code dead from a grep miss alone. Confirmed findings are always **Suggestions** (optional), never Bugs.

### 4. Assess existing PR comments

Fetch all comments on the PR:
- Review comments: `gh api repos/{owner}/{repo}/pulls/<number>/comments`
- Issue-level comments: `gh api repos/{owner}/{repo}/issues/<number>/comments`
- Review summaries: `gh api repos/{owner}/{repo}/pulls/<number>/reviews`

For each comment, critically assess whether it raises a valid concern:
- **Is it a real bug or correctness issue?** Flag for action.
- **Is it a meaningful improvement within the PR's scope?** Flag for action if warranted.
- **Is it a style/preference suggestion with no functional impact?** Skip unless it aligns with project conventions.
- **Is it already addressed by a subsequent commit?** Note as resolved.
- **Is it from an automated tool (e.g., CodeRabbit)?** Evaluate on merit — these can surface real issues but also produce false positives.

### 4a. Consolidate all reviewers into the final review report

Wait until every reviewer has reported: your own review (step 3), the code review (1a), Codex (1b), the independent review (1c), the design challenge if it ran (1d), the language pass (3a), ponytail (3b), and the existing PR comments, including automated ones like CodeRabbit (step 4). Every individual finding must already carry your verdict.

Build one deduplicated list of findings:
- **Merge findings that describe the same underlying issue**, even when reviewers word it differently or point at different lines of the same defect. Keep the most concrete failure scenario among them.
- For each merged finding record:
  - **severity**: Bug, Guideline violation, **Design objection**, or Suggestion (ponytail findings are always Suggestions). A confirmed Design objection is the approach being wrong, so it blocks like a Bug — never fold one into a Suggestion to avoid that, which is the one mislabelling that lets a **Needs rework** PR through `merge-pr`'s gate.
  - **location**: `file:line`, or `the approach` for a Design objection that does not sit at one
  - **issue**: one line, with the concrete failing input or scenario
  - **raised by**: every source that raised it (`Lead` for your own review, `Code review`, `Independent`, `Codex`, `Design`, `Simplicity`, `CodeRabbit`, or a named human commenter). Never write "Claude". Agreement between reviewers that did not share context raises confidence most — `Independent` and `Codex` agreeing is stronger evidence than `Lead` and `Code review` agreeing, since the latter two share this conversation's framing.
  - **verdict** and a one-line reason
  - **action**: *fix before merge* (Confirmed Bug, Guideline violation or Design objection), *optional* (Confirmed Suggestion), *settle first* (Unverified, with what would settle it, and a refuted Bug the independent review still disputes), or *none* (Refuted)
- Decide the overall verdict:
  - **Ready to merge**: nothing to fix before merge and nothing left to settle
  - **Merge after fixes**: list the blocking items
  - **Needs rework**: when the approach itself is wrong; say why in one or two sentences

### 5. Post review on the PR

Post the review directly on the PR so there is a permanent record of the reasoning. **Post it as soon as every reviewer is in** — further verification goes in follow-up comments, not held back for a perfect first post.

**Reply to each inline comment**: for each review comment (inline code comment), reply directly in that thread using `gh api repos/{owner}/{repo}/pulls/<number>/comments/<comment_id>/replies --method POST -f body="..."`. Include your verdict (**Address**, **Skip**, or **Discuss**) and the reasoning. Reference the summary comment for broader context.

**Post the final review report** as a single issue-level comment (`gh pr comment <number> --body "..."`), in exactly this shape:

```
## Review: <Ready to merge | Merge after fixes | Needs rework>. <one-line status>

Reviewers: Code review ✓, Independent ✓, Codex ✓, Design ✓, Simplicity ✓, CodeRabbit ✓, Language ✗
<one line per gap: what is missing, the install command, and what the review
therefore did not do. Omit the whole line when nothing is missing.>
<the size note from step 2, if the diff is over 200 reviewable lines. Omit otherwise.>

**1. Bug: <short title>** (Code review, CodeRabbit) · Confirmed
❌ Open, blocking
`file:line`. What is wrong, its effect, and the fix, in two or three sentences.

**2. Suggestion: <short title>** (Code review) · Unverified
⬜ Open, optional
`file:line`. What it is, and what would settle it.

Refuted: <none, or one line each: title (source), why it does not hold>. Simplicity: <ponytail net, or lean already>.
```

- **Order:** Confirmed and Unverified findings, most severe first. Findings from existing PR comments appear here too, and point to the inline reply rather than repeating it.
- **Title line:** severity and a short title, then the sources in brackets, then the verdict after `·`. There is no separate raised-by, verdict or action line.
- **Status mark:** directly under each title. Use `❌ Open, blocking` for a fix-before-merge item — a confirmed Design objection is one — `⬜ Open, optional`, `⬜ Open, unresolved` for something still to settle, or `✅ Addressed in <sha>`.
- **Body:** as short as possible without losing information: `file:line`, the mechanism, the effect, the fix. Prose never goes in a table cell.
- **Reviewers line:** a tick or cross per source, directly under the header, so a thin review is visible as a thin review rather than read as a clean one. The size note sits with it, for the same reason: both qualify how much the review is worth. `Design` is marked `skipped` rather than `✗` when step 1d was deliberately not run — a deliberate skip is not a gap, and conflating the two trains the reader to ignore the line. No reviewer table and no coverage section beyond it — the brackets already say who raised what.
- **When fixes land after posting,** edit this same comment (`gh api repos/{owner}/{repo}/issues/comments/<id> --method PATCH -F body=@file`) to flip the marks to `✅ Addressed in <sha>` and update the header status. Don't post a second report.

**Verify the comment is actually on the PR before moving on.** `merge-pr` requires it.

### 6. Report findings to the user

Present the same final review report in the conversation so the user can decide what to act on. Add two call-outs that do not go on the PR:
- anything another reviewer caught that your own review (step 3) missed
- where reviewers disagreed, and how you resolved it

### 7. Validate the PR label

Check the PR's current label against the actual diff, using the project profile's label set (or the default set from `create-pr`). If the label no longer fits (e.g., a `refactor` PR gained a bug fix), update it with `gh pr edit <number> --remove-label "<old>" --add-label "<new>"`. If there is no label, add the appropriate one. Report any label changes to the user.

### 8. Update CHANGELOG

Read `CHANGELOG.md` and check whether the PR's changes are already documented under `## [Unreleased]`.

If not present, add an entry:
- Determine the CHANGELOG section from the PR body's `### <CHANGELOG section>` header under `## Summary`. If the header is missing, fall back to the label mapping in `create-pr`'s step 2 table.

Only five CHANGELOG sections are used: `### Added`, `### Refactored`, `### Removed`, `### Changed`, `### Fixed`.

- Use the `## Summary` bullet points as the basis for the entry. Condense them into one entry following the existing format: **bold feature name**, concise description, then the links in the project profile's format (typically the issue and the PR, or the PR alone).

Keep the entry to **two or three sentences**: what changed, any behaviour a user must know about, and the links. Detail belongs in the PR, not here.

Write it for someone using the project on their own data. **Do not cite measurements from a particular dataset** — no cohort names, sample counts, or per-run figures. A proportion or a direction is fine where it tells the reader what to expect; an absolute count from one run is not. Keep machine specifics out entirely.

Honour the **public wording rules** in the project profile — names that must not appear in public text, and the agreed phrasing to use instead.

State any **re-run or rebuild a user will see**, with the trigger that avoids it, drawing on the profile's list of what a change silently invalidates. The dangerous case is a cached artifact that loads with wrong values rather than failing: say plainly that it must be rebuilt.

If already present, verify the entry accurately reflects the current diff and PR summary. Update if the changes have evolved since the entry was written.

Also verify that the PR body's `### <CHANGELOG section>` header matches the label. If they disagree, update the PR body header to match the label (since the label was validated in step 7).

Commit the CHANGELOG update to the PR branch, push, and note the update in the report.

### 9. Verify and mark the QC checklist

Run `gh pr checks <number>` to get CI status. If the project runs a matrix, "tests pass" means every cell of it. Read the PR body and find all QC checkboxes (`- [ ]` items). For each item, verify it is satisfied based on CI results. Mark each verified item as checked by updating the PR body (`gh pr edit <number> --body "..."`).

**Important**: Never check the "I, as a human being, have checked each line of code" item — only a human can mark that. If any other items cannot be confirmed as passing, report which items failed.

### 10. Make changes if approved

Wait for user confirmation before making any code changes. If changes are made, push them to the PR branch.
