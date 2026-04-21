---
name: validation-gate
description: Verify outputs before claiming completion, especially when subtle errors are possible.
---

# Validation Gate

Use this skill before final delivery when the task produced something that can be wrong in subtle ways.

## Purpose

Prevent handoffs that look finished but are not actually correct.

## When to use

- edited or generated documents
- spreadsheets and structured files
- slide decks or reports
- OCR cleanup or text restructuring
- code analysis conclusions based on multiple files
- patches, diffs, or implementation work
- any task where alignment, mapping, or file integrity matters

## Core rule

Do not claim completion until the relevant validation checks have been run or explicitly judged impossible.

Treat validation as a claim gate:
1. identify what could be wrong
2. identify what evidence would support the claim
3. run the smallest fresh checks that meaningfully reduce uncertainty
4. report the result at the strength the evidence allows

## Default workflow

1. **List the main failure modes**
   - wrong file, wrong mapping, wrong version, broken format, unsupported claim, or missed scope

2. **Choose useful checks**
   - reopen the output
   - compare key fields with the source
   - sample-check beginning, middle, and end
   - verify names, order, formulas, links, or cited evidence
   - run the most relevant command, test, or inspection step

3. **Read the result conservatively**
   - what was checked?
   - what passed?
   - what remains uncertain?

4. **Deliver honestly**
   - if something could not be checked, say so explicitly

## Guidance

- Confidence language should not outrun evidence.
- A partial check supports a partial claim, not a stronger one.
- The final message should make the validation scope visible.
