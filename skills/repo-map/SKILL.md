---
name: repo-map
description: Build a fast structural map of a repository and identify the best starting points for deeper reading.
---

# Repo Map

Use this skill when the main goal is to **understand the shape of a repository quickly**.

## When to use

- understand a repository before deeper analysis
- find likely entry points
- identify major directories and module boundaries
- recommend a reading order for a new contributor
- outline where input enters and side effects happen

## Workflow

1. **Identify the repository root and metadata**
   - README
   - package manager or build files
   - test, docs, scripts, and config directories

2. **Build a structural map**
   - entry points
   - core source directories
   - infrastructure and configuration areas
   - integration boundaries
   - test surfaces

3. **Read for hierarchy before details**
   - what owns what
   - what depends on what
   - where user input enters
   - where output or side effects happen

4. **Summarize compactly**
   Suggested sections:
   - Repository goal
   - Key directories
   - Entry points
   - Core call flow or data flow
   - Recommended files to read first

## Guidance

- Prefer breadth-first mapping before deep reading.
- Be explicit about unknown areas.
- Do not imply full repository coverage if only the top layer was inspected.

## Optional output styles

- a 30-second version for orientation
- a deeper technical version for implementation work
