# Architecture Decision-Making Standard

## Purpose

Use this workflow for decisions that materially shape a system's structure, quality attributes, dependencies, interfaces, data, or construction approach. The aim is not to maximize documentation; it is to make consequential choices explainable, testable, and revisitable.

This standard synthesizes established ADR practice (AWS, Google Cloud, Thoughtworks) with quality-attribute trade-off analysis from the Software Engineering Institute's ATAM.

## 1. Decide whether the decision is architecturally significant

Create an ADR when a choice materially affects one or more of:

- system or module boundaries, deployment topology, or architectural style;
- security, privacy, reliability, availability, performance, scalability, or modifiability;
- data ownership, persistence, consistency, migration, retention, or recovery;
- external dependencies, vendor/platform lock-in, or major technology choices;
- APIs, events, protocols, contracts, or compatibility;
- build, test, release, observability, or operational practices with long-term impact;
- cost structure, team ownership, or ability to evolve the system.

Do not create ADRs for routine local implementation details, trivial refactors, or easily reversible choices with negligible system impact. Record small but consequential engineering conventions in a lightweight decision log if useful.

## 2. Frame the decision before proposing a solution

Write a decision brief that states:

- the decision to be made, phrased as one question;
- business outcome and affected users or critical journeys;
- current state and the problem that requires a decision;
- functional requirements and constraints;
- quality-attribute drivers, ranked by importance;
- measurable scenarios where possible;
- decision owner, stakeholders, deadline, and reversibility.

Avoid solution-first framing. Do not start with "Should we use technology X?" until the underlying need and constraints are clear.

### Quality-attribute scenarios

Describe important qualities as stimulus-response scenarios, not vague labels. For example:

"When concurrent purchase requests increase from baseline to peak load, the service must keep p95 response time below the agreed threshold without losing or double-applying a transaction."

Use project-specific thresholds. Do not invent targets when no baseline or business requirement exists; mark them as unresolved inputs.

## 3. Generate and compare credible options

Normally evaluate two to four viable options, including:

- the status quo / do nothing for now;
- the smallest incremental change;
- a more structural alternative when justified.

Do not manufacture alternatives merely to fill a table. Eliminate options that violate hard constraints before scoring.

For each option, assess the same decision drivers:

- functional fit and quality-attribute impact;
- implementation and migration complexity;
- operational burden and failure modes;
- security, privacy, and compliance implications;
- cost now and at plausible future scale;
- reversibility, lock-in, and exit cost;
- team capability and delivery risk.

Use evidence proportionate to risk: existing production measurements, repository inspection, vendor documentation, prototypes, benchmarks, threat analysis, or a time-boxed proof of concept. Label assumptions and evidence quality.

## 4. Analyze trade-offs, not just benefits

For consequential decisions, explicitly identify:

- which qualities improve and which degrade;
- interactions between qualities (for example, stronger consistency versus availability/latency, or isolation versus operational complexity);
- risks introduced, risks reduced, and risks transferred;
- what becomes easier or harder to change later;
- failure scenarios and recovery behavior;
- migration and coexistence requirements.

For high-impact or cross-cutting decisions, use an ATAM-inspired review: identify business drivers, prioritize quality-attribute scenarios, examine architectural approaches against those scenarios, identify sensitivity points and trade-off points, and record risks and mitigations. A full formal ATAM workshop is rarely necessary for a small product team.

## 5. Make the decision

- Name one accountable decision owner.
- Invite only stakeholders who own affected requirements, systems, operations, security, or budget.
- Time-box investigation and review; expand only when evidence shows the decision warrants it.
- State the decision in direct language ("We will..."), not as an ambiguous recommendation.
- Record why alternatives were rejected and what evidence would change the decision.
- Record dissent or unresolved concerns rather than hiding them.
- Prefer the least complex option that satisfies the real constraints and quality goals.
- Prefer reversible decisions when uncertainty is high; defer irreversible commitments until the necessary evidence exists.

A weighted scorecard may help compare options, but scores are decision aids, not objective truth. Define criteria and weights before scoring, show the underlying rationale, and never allow a high aggregate score to conceal a hard security, compliance, or reliability failure.

## 6. Record the decision as an ADR

Use [ADR template](../templates/adr.md). Keep one primary decision per ADR. Link supporting research, design documents, experiments, issues, and pull requests rather than copying large bodies of detail into the record.

Store ADRs in version control near the system they govern, normally under `docs/architecture/decisions/` in the target project. Use sequential identifiers and descriptive filenames.

Recommended lifecycle:

`proposed → accepted → superseded`

Other valid terminal or interim statuses include `rejected`, `deprecated`, and `withdrawn`.

Once accepted, treat the ADR as immutable history. If the decision changes, create a new ADR that references and supersedes the earlier one. Correct factual typos without rewriting the historical rationale.

## 7. Validate the decision after implementation

An accepted ADR is a decision, not proof that the architecture works.

For each important decision, define the validation method:

- automated architecture or contract tests;
- performance/load tests against stated scenarios;
- security review or threat-model checks;
- operational measures, SLOs, alerts, and recovery exercises;
- cost and capacity observations;
- migration verification and compatibility checks.

Where possible, encode enduring constraints as architecture fitness functions: automated tests, policy checks, CI gates, or operational indicators that detect architectural drift. Examples include dependency-direction tests, API compatibility checks, forbidden package dependencies, latency budgets, and infrastructure policy checks.

Specify an owner and review trigger. Revisit when assumptions change, thresholds are breached, a dependency reaches end of life, a new business requirement invalidates a driver, or operational evidence contradicts the ADR.

## 8. Keep the process proportionate

| Decision impact | Expected process |
|---|---|
| Local and easily reversible | Engineer judgment; no ADR |
| Meaningful but bounded | Short ADR, alternatives, one peer review |
| Cross-cutting or hard to reverse | ADR, explicit quality scenarios, evidence/PoC, affected-owner review |
| Critical to security, availability, data integrity, or major spend | Structured risk analysis, specialist review, failure/recovery analysis, explicit approval and validation plan |

Do not turn every design discussion into a committee. The documentation should make future understanding faster, not slow delivery.

## Required outputs

For a significant decision, produce:

1. a concise decision brief;
2. a comparison of credible options and evidence;
3. a selected option with explicit trade-offs and rejected alternatives;
4. an ADR with status, owner, date, and links;
5. a validation plan and revisit triggers.

## Benchmark basis

- AWS Prescriptive Guidance: ADR scope, minimum content, lifecycle, review, and immutable accepted records.
- Google Cloud Architecture Center: requirements, critical user journeys, options, rationale, timestamps, and storing records near code.
- Thoughtworks Enterprise Architecture Playbook: lightweight source-controlled ADRs for decisions affecting structure, quality attributes, dependencies, interfaces, and construction techniques.
- Carnegie Mellon Software Engineering Institute: ATAM analysis of interacting quality attributes, business drivers, scenarios, risks, sensitivity points, and trade-off points.

See source links in the repository README or the research notes accompanying this standard.
