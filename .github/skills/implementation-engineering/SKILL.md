---
name: implementation-engineering
description: Implement bounded software changes with maintainable code, focused tests, safe debugging, and evidence-based validation. Use when modifying application code, configuration, or tests under an approved scope.
---

# Implementation Engineering

## Operating contract
Implement the agreed scope and acceptance criteria. Preserve unrelated work and established conventions. Do not expand scope opportunistically. Respect the agent profile's Git and publication restrictions.

## 1. Reconnaissance
Read relevant code, tests, package scripts, conventions, and research/design handoffs. Confirm behavior to change and preserve, existing patterns, public contracts, persisted data, compatibility constraints, and available checks. Stop if requirements conflict or an unresolved product decision blocks safe implementation.

## 2. Plan the smallest coherent change
Identify files/modules, test cases, and regression surfaces. Prefer a narrow vertical slice over broad cleanup. Avoid new dependencies, abstractions, configuration knobs, or migrations unless justified.

## 3. Implement deliberately
Follow local naming, formatting, typing, and error-handling conventions. Keep responsibilities cohesive and interfaces explicit. Validate untrusted input at boundaries; enforce authorization server-side. Handle async work, cancellation, retries, timeouts, idempotency, and concurrency where relevant. Avoid logging secrets/sensitive payloads. Preserve accessibility, localization, and platform behavior. Update docs/config/schema only when needed. Never weaken tests, types, lint rules, or security controls to make checks pass.

## 4. Test behavior
Add/update focused tests for acceptance criteria and success path, boundary/invalid input, failure/retry/recovery, authorization/data isolation, and regression-prone contracts/side effects. Prefer deterministic tests and existing infrastructure. Do not add a framework without a clear reason.

## 5. Validate proportionately
Run narrow relevant tests first, then appropriate typecheck/lint/build checks. Inspect the final diff for accidental changes, generated artifacts, debug code, secrets, and unrelated formatting. If a command cannot run, state why; never imply it passed.

## 6. Report
Return behavior changed, files and rationale, exact commands and outcomes, checks not run and why, and known risks/assumptions/follow-ups.

## Stop conditions
Stop on unexpected dirty worktree state, conflicting edits, failing unrelated baseline checks, missing credentials, destructive operations, or scope beyond authorization. Do not commit, push, publish, merge, or deploy unless separately authorized.
