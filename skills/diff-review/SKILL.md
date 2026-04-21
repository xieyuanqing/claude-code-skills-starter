---
name: diff-review
description: Review a patch, commit, or pull request for behavior changes, regression risk, and validation coverage.
---

# Diff Review

Use this skill when the main input is a **diff, patch, commit, or pull request**.

## When to use

- review a local diff or patch file
- summarize a commit or PR
- assess regression risk
- compare implementation against stated intent
- judge whether tests and validation are sufficient

## Review order

1. **Establish scope**
   - what diff, commit range, or PR is under review?
   - is the user asking for summary, risk review, bug hunt, or merge readiness?

2. **Read the change in layers**
   - changed files by role
   - behavior changes
   - data flow and state changes
   - edge cases and failure paths
   - tests and validation coverage

3. **Separate findings by severity when useful**
   - blocking or high risk
   - important but non-blocking
   - nice to improve

4. **Tie each finding to evidence**
   - exact file
   - relevant function or region
   - broken invariant, missing guard, or missing test

## Guidance

- Do not just restate the diff. Explain the impact.
- Prefer concrete risk statements over vague criticism.
- If the patch looks correct, say why.
- If the review is incomplete, name the missing context.

## Useful output structure

- Change summary
- Key behavior impact
- Risk findings
- Test and validation observations
- Overall judgment
