---
name: code-analysis
description: Analyze code or a repository to explain structure, behavior, data flow, coupling, and risk.
---

# Code Analysis

Use this skill when the goal is to **understand code well enough to explain it or evaluate it**.

## When to use

- explain what a repository, module, or file does
- trace responsibilities and calling relationships
- assess architecture, coupling, or maintainability risks
- compare two implementations or branches
- identify hotspots before refactoring or feature work

## When not to use

- a quick repository map is enough → use `repo-map`
- the main input is a patch or PR → use `diff-review`
- the priority is diagnosis of a failure → use `bug-tracing`
- the user clearly wants implementation work first

## Workflow

1. **Clarify the target**
   - what code or repository should be inspected?
   - is the goal explanation, risk review, comparison, or trace analysis?

2. **Map the scope before going deep**
   - identify entry files, configs, and high-signal directories
   - avoid reading the whole repository unless needed

3. **Read for structure first**
   - entry points
   - main modules and responsibilities
   - data flow and call flow
   - external dependencies and integration points

4. **Answer in a structured way**
   Suggested sections:
   - Goal and conclusion
   - Key modules
   - Call flow or data flow
   - Main risks or unknowns
   - Recommended next steps

## Guidance

- Prefer high-signal evidence over shallow scanning.
- Separate **confirmed**, **likely**, and **unknown**.
- Quote concrete files, functions, commands, and observations.
- If the repository is large, narrow scope deliberately instead of pretending full coverage.

## Output checklist

Before finishing:
- state what was inspected
- make the main conclusion explicit
- identify any missing context that limits confidence
