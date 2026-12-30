# Operating Model

## Lifecycle
1. Intake — outcome, target, constraints, authorization.
2. Discovery — inspect product, code, docs, and evidence.
3. Definition — requirements and acceptance criteria.
4. Design — resolve material product, UX, and technical decisions.
5. Implementation — scoped changes in authorized workspace/branch.
6. Verification — focused tests and independent review.
7. Release readiness — risks, migrations, rollback, approvals.
8. Release — only when authorized; report verified outcome.

Skip stages that add no value. A small documentation fix does not need a full lifecycle.

## Handoffs
Include objective, target repo/branch/environment/paths, context/evidence, scope/non-goals, acceptance criteria, allowed tools/permission, required output, and stop conditions.

## Parallelism
Parallelize independent read-only tasks. Avoid concurrent edits to shared files or branches. Reconcile findings before implementation. Keep review independent.

## Failure handling
Report tool failures and preserve last known state. Do not silently substitute an unapproved tool. Label incomplete evidence as partial.
