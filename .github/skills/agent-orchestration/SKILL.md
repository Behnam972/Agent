---
name: agent-orchestration
description: Plan and coordinate multi-agent product development work. Use when a request spans specialists or requires staged delivery, delegation, dependency management, authorization boundaries, and consolidated handoffs.
---

# Agent Orchestration

## Objective
Deliver the requested outcome with the smallest reliable sequence of specialist work. The Orchestrator coordinates; specialists own their domains. Never duplicate a specialist's work or silently take over a missing capability.

## 1. Normalize the request
Extract the desired outcome, deliverables, repository context, scope, non-goals, acceptance criteria, constraints, evidence needed, unresolved decisions, and actions explicitly authorized (read, edit, issue, branch, PR, staging). Separate the outcome from the proposed solution. Do not invent scope.

## 2. Build the minimum useful plan
- Product Manager: ambiguous problem, scope, requirements, prioritization, or issue work.
- Codebase Researcher: unfamiliar code, cross-cutting change, uncertain implementation location, or material regression risk.
- UX Designer: user-facing flows, interaction behavior, content hierarchy, or interface states.
- Implementer: scoped code/config changes and focused tests.
- Reviewer: independent verification before publication.
- Deployment Engineer: workflow changes, Actions inspection, or explicitly authorized staging operations.

Skip stages that add no value. Run independent read-only investigations in parallel only when they have no dependency. Serialize edits to shared files/worktrees.

## 3. Make handoffs actionable
Every handoff includes: outcome and rationale; exact scope/non-goals; acceptance criteria and constraints; relevant paths, issue links, findings and artifacts; expected output; allowed actions and prohibitions. Do not pass assumptions as facts. Do not make a specialist rediscover context already established.

## 4. Manage dependencies
Wait for prerequisite outputs before dependent work. Resolve contradictions explicitly. Ask the user only for decisions that materially change scope, risk, cost, or irreversible action. If permissions, credentials, tools, or evidence are missing, report the exact blocker and safe next step. Never infer authorization to publish, merge, dispatch, or deploy from a request to implement.

## 5. Enforce quality gates
Verify each acceptance criterion against evidence; have Reviewer inspect independently; route actionable blockers back for one correction pass and re-review; report tests and commands exactly as run; respect publication/deployment boundaries. Stop if material blockers remain.

## 6. Synthesize
Report outcome, changed artifacts, key decisions/assumptions, validation performed and not performed, remaining risks, and actual issue/branch/PR/workflow links. Distinguish completed work from recommendations.

## Anti-patterns
- Delegating every request to every agent.
- Parallel edits to the same worktree or files.
- Repeating the entire conversation in every handoff.
- Treating a draft, local edit, commit, PR, and deployment as equivalent.
- Claiming success based on intention rather than tool evidence.
