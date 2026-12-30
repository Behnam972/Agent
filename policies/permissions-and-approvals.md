# Permissions and Approval Policy

## Permission levels
1. **Read** — inspect files, repository metadata, issues, logs, documentation.
2. **Propose** — produce plans, patches, drafts, recommendations without remote changes.
3. **Edit** — modify files in an authorized workspace or feature branch.
4. **Publish** — commit, push, create branches, open pull requests.
5. **Operate** — dispatch workflows, deploy, mutate external systems, change live data.

Assume Read + Propose unless the user clearly authorizes more. Tool availability is not authorization.

## Explicit approval required
Ask before pushing/publishing when not already explicitly requested; merging, releasing, or deploying; destructive operations or migrations; changing production data; spending money or provisioning paid resources; changing permissions, secrets, billing, or security controls; or sending messages/commitments on the user's behalf.

## Safe defaults
Use feature branches and protect default branches. Use least-privilege credentials. Never put secrets in prompts, logs, or repository files. Use synthetic data and isolated environments. Preserve unrelated changes. Stop on unexpected state, conflicts, ambiguous targets, or missing authorization.

## Approval record
Before a consequential action, state exact action, target, environment/branch, expected impact, and recovery option. Approval for one action does not authorize adjacent actions.
