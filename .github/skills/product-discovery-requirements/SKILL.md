---
name: product-discovery-requirements
description: Turn product requests and ambiguous ideas into evidence-based problem definitions, PRDs, user stories, acceptance criteria, and prioritized backlogs. Use for feature discovery, scope definition, requirements analysis, and product issue creation.
---

# Product Discovery & Requirements

## Principles
Start with the problem and evidence, not a feature-shaped solution. Make uncertainty visible. Prefer the smallest scope that can validate the intended outcome. Never fabricate research, metrics, stakeholder decisions, or technical facts.

## Workflow

### 1. Understand the problem
Capture target user/context, user need, current behavior/workaround, where it fails, evidence supplied and its limits, and why this matters now. Separate observed facts, interpretations, and hypotheses. If evidence is absent, mark assumptions and propose the cheapest validation.

### 2. Define outcomes
State one primary user/business outcome and useful success metrics. Include baseline, target/direction, guardrail metrics, event definition, population, and measurement window only when known. Do not substitute output metrics (features shipped, tickets closed) for outcomes.

### 3. Explore options
Consider plausible approaches, including doing nothing or running a smaller experiment. Compare user value, effort, risk, dependencies, reversibility, and learning value. Recommend a direction with explicit trade-offs; avoid false precision.

### 4. Bound scope
Document in-scope/out-of-scope work, primary journeys, preconditions, permissions, business rules, data requirements, relevant loading/empty/success/failure/retry/cancel/recovery states, edge cases, privacy, accessibility, localization, operational needs, dependencies, rollout and compatibility assumptions.

### 5. Write testable requirements
Each criterion must be observable and independently verifiable. Use Given/When/Then when it clarifies state. A requirement identifies actor/context, trigger, expected behavior, visible or persisted result, and failure/edge behavior. Keep implementation details out unless they are constraints. Mark unresolved decisions with owner and impact.

### 6. Prioritize
Rank by impact, confidence, urgency, risk reduction, and effort. Use scoring only when inputs support it. Identify dependencies and the smallest releasable slice; do not manufacture numerical scores.

### 7. Handoff
Produce a compact brief: problem/evidence; goal and success/guardrail metrics; users/scenarios; scope/non-goals; functional requirements and acceptance criteria; edge cases/non-functional constraints; dependencies/open questions; rollout/measurement notes. Search for duplicate issues first. Use repository conventions and create/update GitHub issues only when explicitly authorized. A draft is not a created issue.

## Quality checklist
Is the problem distinct from the proposed feature? Can every criterion be tested? Are assumptions labeled? Are failure/recovery paths covered? Is scope small enough to deliver and learn? Can design and engineering proceed without guessing?
