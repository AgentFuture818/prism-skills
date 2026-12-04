---
name: diagnose
description: Manual root-cause bug and performance diagnosis: red-capable feedback loop first, minimal repro, falsifiable hypotheses, regression test. Run only when explicitly requested.
disable-model-invocation: true
---

Find and lock down a root cause. Never theorize before a red-capable feedback loop exists. Redact all secrets/PII in shown output.

## 1. Build a tight red loop (required gate)
Construct one fast, deterministic command (test, CLI fixture, HTTP script, fuzz/stress loop, or timing baseline for perf) that reproduces the **exact reported symptom** and fails on it.
Run it and show the red output. If you cannot build one, stop, list what you tried, and ask for the missing env/trace — do not guess.

## 2. Minimize
Shrink inputs, state, and steps one cut at a time until every remaining element is load-bearing (removing any element turns the loop green).

## 3. Hypothesize & isolate
Write 3–5 ranked, falsifiable hypotheses:
`If <cause>, then <probe/change> will <specific observable result>.`
Test one variable at a time (debugger, targeted profiler/query plan for perf, or logs prefixed `[DEBUG-<id>]`).

## 4. Fix & lock down
1. Write a failing regression test at the real public seam reproducing the minimized case; confirm red. For performance regressions, assert a deterministic work-count metric (queries, allocations, iterations) in the test suite and verify wall-clock improvement via the Step 1 baseline separately — never commit flaky wall-clock test assertions. (If no valid seam exists, report the architectural gap.)
2. Apply the minimal fix; confirm the regression test and original un-minimized loop both pass.
3. Verify zero `[DEBUG-...]` logs (`grep`) and zero untracked scratch/repro files (`git status`). State the verified root cause in output.
