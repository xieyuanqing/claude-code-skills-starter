---
name: task-tracker
description: Keep multi-step work legible and resumable with lightweight task notes.
---

# Task Tracker

Use this skill when a task is long enough that progress should not live only in short-term chat context.

## When to use

- the task has 3 or more ordered steps
- the work may span many tool calls or sessions
- restart recovery matters
- validation evidence should be written down before completion
- the task is autonomous enough to drift without a written source of truth

## Default structure

Create a lightweight task directory with files such as:

```text
<task-root>/
  TODO.md
  PROGRESS.md
  FINDINGS.md   # optional
```

### Suggested file roles

- `TODO.md` — goal, ordered steps, and exactly one current step
- `PROGRESS.md` — status, decisions, blockers, validation notes, and resume point
- `FINDINGS.md` — reusable facts, comparisons, and evidence gathered during the task

## Workflow

1. create the task directory early
2. write the goal and ordered steps
3. keep exactly one current step active
4. record decisions that matter for resuming later
5. record validation evidence before claiming completion
6. update the resume point whenever the work direction changes

## Guidance

- Keep it lightweight. The tracker should reduce drift, not become bureaucracy.
- Once created, treat the task files as the source of truth.
- Record failed attempts only if they help avoid repeated mistakes.

## Useful progress format

- Task
- Status
- Current step
- Decisions
- Validation notes
- Resume point
