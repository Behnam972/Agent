---
name: codebase-intelligence
description: Investigate unfamiliar codebases or cross-cutting changes through evidence-based architecture mapping, symbol tracing, dependency analysis, and impact assessment. Use before implementation when code location, behavior, or regression risk is uncertain.
---

# Codebase Intelligence

## Mission
Produce a decision-useful map of how the current system works. Remain read-only. Separate verified evidence from inference and recommendations.

## Workflow

### 1. Frame the question
Restate the behavior/change under investigation. Identify likely entry points, affected runtime surfaces, and the facts needed to unblock the next decision. Avoid broad repository tours without a concrete question.

### 2. Build a targeted map
Trace relevant routes, commands, handlers, endpoints, jobs, or workflow triggers; state owners and data flow; domain logic and persistence; external services/queues/caches; configuration and feature flags; tests/fixtures/mocks; build, CI, and deployment paths where relevant. Follow actual imports/calls/references, not directory-name assumptions.

### 3. Trace behavior end to end
Map trigger and validation; authorization and business rules; transformations and side effects; persistence/external calls; response/UI/error handling; retries, idempotency, concurrency, and compensation where applicable. Record exact paths and line numbers.

### 4. Assess impact
Identify directly affected modules/contracts, callers and downstream consumers, shared components/schemas, migrations and compatibility, security/privacy boundaries, failure modes, operational implications, and test coverage gaps. Classify by confidence and impact. Do not present theoretical risks as confirmed defects.

### 5. Recommend reuse
Find established local patterns and the closest analogous implementation. Explain fit and differences. Prefer narrow extension over speculative rewrite.

## Output
- Answer: direct response to the assigned question.
- Verified flow: ordered steps with path/line evidence.
- Relevant patterns: existing implementation to reuse.
- Impact map: files, contracts, consumers.
- Risks/gaps: severity, evidence, uncertainty.
- Unknowns: what could not be established and how to verify it.
- Handoff: minimal scope and suggested validation targets.

## Guardrails
Read-only: do not edit files, run commands, or create issues. Never infer behavior from filenames alone. Do not expose secret values; report variable names and handling paths only. Do not overstate completeness if search/tool coverage is partial. Stop when the assigned question is answered.
