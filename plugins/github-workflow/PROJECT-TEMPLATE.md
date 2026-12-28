# Project profile

Copy this to `.agents/project.md` in a repository that uses the `github-workflow`
skills. The skills are installed globally, per agent; this file is the only part
that lives in the project, and it is also how the repository records that it
expects the plugin at all.

Delete any section that does not apply. Keep it short — this is a profile, not
documentation.

---

## Agent plugins

Which plugins this repository's workflow assumes, so a clone can tell:

```
grimoire/github-workflow   # /create-pr, /review-pr, /merge-pr
grimoire/cpp-expert        # language pass used by review-pr (drop or swap per language)
```

The workflow plugin is language-agnostic. Whatever the review should know about
*this* language — the standard in use, which of its facilities the code ought to
be reaching for, its characteristic mistakes — belongs in a language plugin named
here, which `review-pr` invokes at step 3a.

## Repo

`<owner>/<name>`

## What this project is

One sentence, written for a reviewer who has never seen it. `review-pr` passes
this to the reviewers it launches.

## Defect class

The mistake this codebase gets wrong most often, in one or two sentences. The
reviewers are told to hunt this hardest. Examples: off-by-one and strand
orientation in genomic coordinates; wildcard constraints that silently fail to
match; integer overflow in index arithmetic.

## Language and idioms

The dialect and house style of *this* project — the part no language plugin can
know. The standard or runtime version in use, the facilities the code is expected
to reach for, the ones it has ruled out, and the file conventions. Example:

```
C++20, no exceptions, no RTTI. snake_case throughout. `[[nodiscard]]` on every
factory and getter. Concepts, not `enable_if`. `std::span` over pointer+length.
Headers `.hpp`, implementation `.cpp`. A bare `new`/`delete` needs a reason.
```

**Start from a default instead of a blank section.** The plugin ships filled-in
defaults under `defaults/` — copy the one for your language into this section and
edit it:

```
cat ~/.claude/plugins/cache/grimoire/github-workflow/*/defaults/cpp.md
```

They are starting points, not configuration: once copied, the file is yours and
nothing reads the plugin's copy again. Adjust freely, delete what does not apply,
and fill in the bracketed decisions.

`review-pr` reads this at step 3 and reviews against it. It is independent of
whether a language plugin is installed: this section is about the project's
choices, the plugin about the language's standing practice.

## Labels

The label set in use, if it differs from the skill's default table. Note any
default label this repo does not have, and any extra one it does.

## Branch naming

`<prefix><short-description>` or `<prefix><short-description>-<issue>` — say
which, with one real example from the repo's history.

## Verify before pushing

The command that proves a change works, and what a passing result looks like.
Prefer the real thing over a reproduction: the actual test suite, the actual
build, the actual workflow rule.

```
<command>
```

Note any environment quirk needed to run it — an interpreter that must be called
by absolute path, an activation that does not work non-interactively, a
dependency that must be installed from scratch to prove a pin.

## CI

What runs on a PR, and what "tests pass" therefore means. Name the matrix if
there is one.

## What a change silently invalidates

The cached or derived artifacts that go stale, and the trigger that avoids a
needless rebuild. The dangerous case is an artifact that loads with **wrong
values rather than failing** — list those explicitly, because the CHANGELOG has
to tell users to rebuild.

## CHANGELOG

The link format for entries, for example:

```
([#<issue>](https://github.com/<owner>/<name>/issues/<issue>), [#<pr>](https://github.com/<owner>/<name>/pull/<pr>))
```

Say whether entries cite the issue, the PR, or both.

## Releases

Whether this project releases on a schedule, on every change, or only when a
downstream consumer needs one — and therefore whether a long `## [Unreleased]`
section is normal or a backlog.

## Taboos

Names, tools or comparators that must not appear in public text (PRs, issues,
CHANGELOG), with the agreed phrasing to use instead. Also anything that must
never be stated publicly, such as cluster or infrastructure specifics.
