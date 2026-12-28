# grimoire

A personal Claude Code plugin marketplace.

## Plugins

- **github-workflow** — PR workflow as three skills: `create-pr`, `review-pr`, `merge-pr`. Handles branching, labels, the multi-reviewer review report, the CHANGELOG entry and the QC checklist. Language-agnostic: per-project settings come from `.agents/project.md`.
- **cpp-expert** — C++ best practices skill (`cpp-coding-standards`) derived from the C++ Core Guidelines. Auto-loads when reviewing or writing C++.
- **peer-review** — Review skills for authors' own manuscripts. Currently `pre-submission-review`: rebuilds the paper's argument, checks stated gaps and claims against the literature (OpenAlex, Crossref), and writes a Markdown report with a readiness verdict. Work in progress, not yet tested on a real manuscript.

## Install

```
/plugin marketplace add riasc/grimoire
/plugin install github-workflow@grimoire
/plugin install cpp-expert@grimoire
/plugin install peer-review@grimoire
```

An install is scoped `user` (every project on the machine), `project`, or
`local`. Either way the plugin files live under `~/.claude/plugins/`, never in
the repository, so a plugin installed for one checkout is absent in the next.
`~/.claude/plugins/installed_plugins.json` is the ground truth, and it is why a
project records the plugins it expects in `.agents/project.md` (see below).

## Update

```
/plugin marketplace update grimoire
```

## Three axes

A review needs three kinds of knowledge, and they change at different rates, so
they live in different places:

| Knowledge | Where | Changes when |
|---|---|---|
| Workflow machinery — branching, labels, report format, CHANGELOG, merge checks | `github-workflow` plugin | you improve the process |
| Language practice — the standing corpus: ownership, lifetimes, value semantics, UB classes | a language plugin (`cpp-expert`, …) | the language moves |
| Project specifics — repo slug, **the dialect and idioms this project chose**, defect class, what goes stale, how to verify | `<repo>/.agents/project.md` | per project |

The second and third rows are easy to confuse. *Which standard this project
targets and which facilities it has ruled out* is a project choice and goes in
the profile; nobody else can know it. The language plugin holds what is true in
every repository using that language. Its value there is not knowledge the
reviewer lacks — it is consistency: reviewing a language cold, the sweep catches
the dangling reference and forgets the rule of five. A written checklist makes it
repeatable.

`review-pr` runs the machinery, reads the project profile at step 0, and invokes
the language plugin at step 3a. Keeping them apart is what stops the C++ rules from
leaking into a Python repo's review.

**Finding the bugs is not this plugin's job.** Step 1a hands that to the built-in
`/code-review`, which every install already has, so `github-workflow` works on its
own — install it without a language plugin and the review still reviews. What the
plugin adds around that engine is the second opinion from a different model family
(Codex), an independent reader launched without this conversation's context, a
challenge aimed at the approach rather than the code inside it, the simplicity pass
(ponytail), the language checklist, the merit assessment of existing PR comments,
and the verdict-per-finding consolidation into one posted report.

Every reviewer is counted on the report's `Reviewers:` line, so a thin review reads
as a thin review instead of a clean one. They are not all alike:

- The **engine** and the **independent reader** need no install — one ships with
  Claude Code, the other is a subagent — so they cannot be absent.
- **Codex**, the **design challenge**, **ponytail** and the **language checklist**
  each need a plugin. An absent one gets a cross and its install command.
- The **design challenge** is additionally conditional on the change: it is marked
  `skipped` for a fix, a bump, a docs change or a release, because a deliberate
  skip is not a gap and marking it as one teaches the reader to ignore the line.

## Using github-workflow in a project

The skills install globally; nothing lands in the project folder. What varies per
project — the repo slug, the label set, how to verify a change, what CI runs, what
a change silently invalidates — lives in one file in the repository:

```
.agents/project.md
```

Copy `plugins/github-workflow/PROJECT-TEMPLATE.md` and fill it in. The skills read
it at step 0 and fall back to `AGENTS.md`, then `CLAUDE.md`. Without it they still
work from the generic defaults, but the review is generic too: the profile's
*defect class* and *what a change silently invalidates* sections are what make the
review catch real bugs in this codebase rather than textbook ones.

That file is also how a clone can tell which plugins the workflow assumes — its
first section lists them. A globally installed plugin is otherwise invisible from
inside the repository.

## Layout

```
grimoire/
├── .claude-plugin/marketplace.json    # catalog
└── plugins/
    ├── github-workflow/
    │   ├── .claude-plugin/plugin.json
    │   ├── PROJECT-TEMPLATE.md        # copy to <repo>/.agents/project.md
    │   ├── defaults/                  # starting points for the profile's
    │   │   ├── cpp.md                 #   "Language and idioms" section —
    │   │   └── python.md              #   copy one in, then edit it
    │   └── skills/
    │       ├── create-pr/SKILL.md
    │       ├── review-pr/SKILL.md
    │       └── merge-pr/SKILL.md
    ├── cpp-expert/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/
    │       └── cpp-coding-standards/SKILL.md
    └── peer-review/
        ├── .claude-plugin/plugin.json
        └── skills/
            └── pre-submission-review/
                ├── SKILL.md
                └── references/
```

Skills are discovered from `skills/<name>/SKILL.md`, each with `name` and
`description` frontmatter. One `skills/` directory can serve several agents: other
tools read it through their own manifest (`.codex-plugin/plugin.json` and friends)
without the content being duplicated.
