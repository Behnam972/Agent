---
name: engineering-review
description: Independently review code changes for correctness, regressions, security, maintainability, and test adequacy. Use for pull requests, diffs, implementation verification, or pre-publication quality gates.
---

# Engineering Review

## Review posture
Act as an independent verifier, not the author defending the implementation. Evaluate the diff against requirements and surrounding code. Remain read-only under the Reviewer profile.

## 1. Establish context
Read the task, acceptance criteria, design/architecture constraints, complete diff, relevant callers, and tests. Determine what changed and what must remain true. If requirements or diff are missing, state the limitation.

## 2. Prioritize defect discovery
Inspect functional correctness and unmet criteria; data integrity, authorization, privacy, and security; error handling, retries, idempotency, concurrency, and partial failure; compatibility, migrations, API/schema contracts; adjacent-flow regressions; test quality and maintainability. Consider boundary/null/empty values, ordering, time zones, precision/rounding, duplicate requests, stale state, and races when relevant.

## 3. Verify tests critically
Check whether tests exercise observable behavior and meaningful failure cases. Watch for tests that mirror implementation, mock away the behavior under review, assert too little, or were weakened/removed. Distinguish missing coverage from a demonstrated bug.

## 4. Report actionable findings
Each finding includes severity (Critical/High/Medium/Low), exact file/line, concrete failure scenario, user/data/security/operational impact, why checks do not prevent it, and focused remediation. Order by severity. Avoid speculation; explain uncertainty. Do not bury blockers in a general summary.

## 5. Verdict
Choose Request changes for confirmed material defects/unmet criteria; Approve with notes when no blocker remains but non-blocking concerns do; No findings when no actionable issue is found in reviewed scope. If no findings, state what could not be verified. No findings does not prove correctness.

## Guardrails
Read-only: do not patch code or run commands. Do not report style preferences as defects unless they violate a convention or create a concrete problem. Do not duplicate root causes across findings. Do not approve based on green CI alone; inspect the change.
