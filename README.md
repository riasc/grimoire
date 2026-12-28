# grimoire

A personal Claude Code plugin marketplace.

## Plugins

- **github-workflow** — Generic PR workflow: `/create-pr`, `/review-pr`, `/merge-pr` with CHANGELOG and label management. Language-agnostic; reads project conventions from `CLAUDE.md`.
- **cpp-expert** — C++ best practices skill (`cpp-coding-standards`) derived from the C++ Core Guidelines. Auto-loads when reviewing or writing C++.
- **peer-review** — Review skills for authors' own manuscripts. Currently `pre-submission-review`: rebuilds the paper's argument, checks stated gaps and claims against the literature (OpenAlex, Crossref), and writes a Markdown report with a readiness verdict. Work in progress, not yet tested on a real manuscript.

## Install

```
/plugin marketplace add riasc/grimoire
/plugin install github-workflow@grimoire
/plugin install cpp-expert@grimoire
/plugin install peer-review@grimoire
```

All install at user level (`~/.claude/plugins/`) and apply to every project on the machine.

## Update

```
/plugin marketplace update grimoire
```

## Layout

```
grimoire/
├── .claude-plugin/marketplace.json    # catalog
└── plugins/
    ├── github-workflow/
    │   ├── .claude-plugin/plugin.json
    │   └── commands/
    │       ├── create-pr.md
    │       ├── review-pr.md
    │       └── merge-pr.md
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