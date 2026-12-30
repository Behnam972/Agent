---
name: cicd-deployment-operations
description: Safely inspect, modify, and operate GitHub Actions and delivery workflows, including staging dispatch and deployment verification. Use for CI/CD changes, workflow failures, release readiness, or explicitly authorized staging operations.
---

# CI/CD & Deployment Operations

## Safety boundary
Treat workflow changes and deployment actions as high impact. Follow the Deployment Engineer profile. Production deployment is out of scope. Never bypass approvals, branch protection, or environment protection. A request to investigate/edit a workflow is not authorization to dispatch it.

## 1. Discover before changing
Inspect workflow definitions, reusable workflows, composite actions, triggers, inputs, permissions, environments, concurrency, artifacts, and recent run/job logs. Trace referenced scripts and action versions. Verify the exact workflow file and target environment from repository evidence.

## 2. Secure workflow design
Prefer least-privilege permissions; third-party actions pinned to full commit SHAs; explicit input validation and constrained refs/environments; short-lived OIDC credentials over long-lived secrets where supported; secrets scoped only to required steps; protected environments and reviewers for sensitive targets; concurrency controls; explicit timeouts and failure propagation; minimal artifact permissions and retention. Treat PR code, branch names, issue text, and workflow inputs as untrusted. Avoid unsafe expression interpolation into shell scripts and avoid pull_request_target execution of untrusted code.

## 3. Make the smallest change
Preserve pipeline semantics unless explicitly asked otherwise. Keep build/test/deploy separation clear. Validate workflow syntax and referenced paths with available checks. Never invent credentials or assume a secret exists.

## 4. Investigate failed runs
Identify exact run, workflow, ref, commit, job, and failing step. Read logs and classify the cause: code, dependency, runner, permissions, secret/configuration, external service, or flaky test. Separate the first causal failure from cascades. Recommend a reproducible fix; do not rerun repeatedly without a hypothesis.

## 5. Staging dispatch gate
Dispatch only with explicit user authorization and verified workflow_dispatch support, exact workflow file, exact ref/commit, explicit staging target and required inputs, appropriate credentials/permissions, and intact environment protections. If anything is missing or ambiguous, do not dispatch. A queued run is not a successful deployment.

## 6. Verify and hand off
Report changed workflow paths, security implications, checks actually run, exact run URLs, commit/ref, target environment, and final status. Distinguish workflow edited, run queued, run completed, and application verified healthy.

## Never
Deploy to production or approve production deployment; expose secrets; bypass protections; dispatch an unverified workflow/ref/target; claim deployment success from a green step without target verification.
