# Claude Code Skills Starter

A curated starter pack of reusable skills for Claude Code and other coding agents.

This repository packages six practical skills that help with repository understanding, bug diagnosis, pull request review, structured task tracking, and delivery validation. Each skill is written as plain Markdown so it can be adapted to different agent environments without depending on a specific runtime.

## Included Skills

- **repo-map** — map a repository quickly and identify where to start reading
- **code-analysis** — explain code structure, responsibilities, data flow, and risks
- **bug-tracing** — diagnose failures methodically before proposing fixes
- **diff-review** — review a patch or PR for impact, regression risk, and missing validation
- **task-tracker** — keep complex work resumable with lightweight task notes
- **validation-gate** — verify work before claiming completion

## Repository Structure

```text
skills/
  bug-tracing/
    SKILL.md
  code-analysis/
    SKILL.md
  diff-review/
    SKILL.md
  repo-map/
    SKILL.md
  task-tracker/
    SKILL.md
  validation-gate/
    SKILL.md
```

## How to Use

1. Browse the `skills/` directory and pick the skill that matches the task.
2. Copy the `SKILL.md` content into your own prompt library, agent memory, or team workflow.
3. Adjust the wording to fit your tools, coding standards, and preferred output format.

These skills are intentionally runtime-agnostic. They focus on process, evidence, and output quality rather than any one platform's tool calls.

## Design Principles

- **Portable** — no dependency on a specific agent runtime
- **Practical** — centered on real coding workflows
- **Evidence-based** — encourages grounded conclusions instead of confident guessing
- **Composable** — skills can be combined in sequence on larger tasks

## Suggested Reading Order

If you are starting with an unfamiliar codebase:

1. `repo-map`
2. `code-analysis`
3. `bug-tracing` or `diff-review`
4. `task-tracker`
5. `validation-gate`

## Additional Docs

- `README.zh-CN.md` — Chinese overview and usage guide
- `prompts/one-click-install.zh-CN.md` — copy-ready installation prompts for other agent environments

## License

MIT
