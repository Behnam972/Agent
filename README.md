# PDLC agents

Open this repository in VS Code, choose the **Copilot** harness, then select **Orchestrator**. Ask for the outcome and specify any permitted remote actions, such as creating an issue, publishing a feature branch, or running staging. The Orchestrator delegates only the stages needed.

- Product Manager: acceptance criteria and GitHub issues.
- UX Designer: design artifacts in the repo, not Figma edits.
- Codebase Researcher: read-only discovery when needed.
- Implementer: scoped edits, tests, and explicitly authorized Git sync or feature-branch publication.
- Reviewer: read-only verification before publication.
- Deployment Engineer: workflow edits, run inspection, and explicitly authorized staging dispatch. Production deployment is out of scope.

Git operations require an authenticated checkout; issue, PR, and Actions operations also require authenticated GitHub CLI (`gh`) and appropriate repository permissions. The staging workflow must already exist and support manual dispatch. Tool allowlists do not grant credentials. Shell-enabled agents can run other commands if permitted by the runtime, so enforce branch and environment protections on GitHub and keep Copilot tool approvals enabled. No hooks or MCP servers are required.

Try a read-only smoke test first: `Use Codebase Researcher to map the available agent profiles and cite their paths.` Confirm a real subagent invocation in the tool activity. The separate Claude Code agent is not part of this Copilot chain.

## Specialist skills

The specialist profiles load focused, reusable guidance from `.github/skills/`:

| Agent | Skill |
| --- | --- |
| Orchestrator | [Agent Orchestration](.github/skills/agent-orchestration/SKILL.md) |
| Product Manager | [Product Discovery & Requirements](.github/skills/product-discovery-requirements/SKILL.md) |
| UX Designer | [UX Design & Interaction Systems](.github/skills/ux-design-systems/SKILL.md) |
| Codebase Researcher | [Codebase Intelligence](.github/skills/codebase-intelligence/SKILL.md) |
| Implementer | [Implementation Engineering](.github/skills/implementation-engineering/SKILL.md) |
| Reviewer | [Engineering Review](.github/skills/engineering-review/SKILL.md) |
| Deployment Engineer | [CI/CD & Deployment Operations](.github/skills/cicd-deployment-operations/SKILL.md) |

Skills are kept separate from short agent profiles so each specialist can load deeper procedures when relevant. The existing [Prototype skill](.github/skills/prototype/SKILL.md) remains available for throwaway UI/state-model experiments.

## Prototype skill

Use the [Prototype skill](.github/skills/prototype/SKILL.md) for throwaway UI or state-model experiments. Vendored unchanged from [Matt Pocock's skills repository](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/prototype), with its [MIT license](.github/skills/prototype/LICENSE).

Use local, stubbed data by default. Keep prototypes out of `main`. The skill does not authorize creating branches, committing, pushing, or posting to issues; get explicit approval before taking those actions.
