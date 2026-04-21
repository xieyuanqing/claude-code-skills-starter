---
name: bug-tracing
description: Diagnose a bug, failure, stack trace, flaky behavior, or wrong output before proposing a fix.
---

# Bug Tracing

Use this skill when the goal is to understand **why something is failing**.

## When to use

- stack trace or error log analysis
- wrong output or wrong behavior investigation
- flaky or intermittent failures
- runtime state that does not match expectations
- situations where repeated fix attempts are wasting time

## Core workflow

1. **Define the failure clearly**
   - expected behavior
   - actual behavior
   - reproduction steps if known
   - logs, stack traces, screenshots, or environment details

2. **Establish the evidence floor**
   - can the issue be reproduced reliably?
   - if not, what concrete evidence is still available?
   - what changed recently that could matter?

3. **Trace the path from input to failure**
   - entry point
   - transformation path
   - state mutation points
   - external calls, storage, configuration, or network boundaries

4. **Instrument boundaries first when multiple components are involved**
   - inspect what enters each component
   - inspect what leaves each component
   - verify config and state propagation across layers
   - locate where the failure first becomes visible

5. **Test one hypothesis at a time**
   - state the most likely root-cause theory
   - identify the smallest check that can confirm or reject it
   - avoid bundling multiple speculative fixes together

6. **Classify findings honestly**
   - confirmed cause
   - likely cause
   - possible but unconfirmed

## Guidance

- Separate symptom from cause.
- Do not jump to edits before establishing a plausible failure path.
- Prefer one strong theory with evidence over many weak guesses.
- If two or three fixes have already failed, question the assumptions instead of trying a fourth patch blindly.

## Useful output structure

- Failure summary
- Evidence reviewed
- Likely execution path
- Confirmed findings
- Open questions
- Recommended next check or fix direction
