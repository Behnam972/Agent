# Tool Capability and Environment Policy

Instructions do not grant capabilities. Verify the tools available in the current session.

| Capability | Required | Does not grant it |
|---|---|---|
| GitHub read/edit | Connected GitHub app with repo permission | Naming a repository |
| Local files/terminal | Local coding runtime, desktop capability, or mounted workspace | GitHub connection in browser chat |
| Browser interaction | Browser-control tool, Computer Use, or reachable automation service | Playwright dependency/test file |
| Playwright execution | Node/runtime, browsers, target, execution environment | MCP instructions alone |
| Remote MCP | Supported ChatGPT plan/workspace and reachable authenticated endpoint | Local stdio server without a bridge |
| CI | Configured workflow, runner, secrets, permissions | Workflow YAML alone |
| Independent subagents | Product surface/runtime with real delegation | Markdown role profiles |

## Accurate reporting
Say "inspected through connected GitHub" when that's what happened; "drafted a Playwright test but did not execute it" when applicable; "performed a reviewer role pass" when the same model did it. Claim a separate subagent only after a real separate invocation.

## Playwright
Use Playwright Test for deterministic regression/E2E suites. Use Playwright MCP or browser control for interactive exploration when available. Bound duration, pages, actions, retries, and hostnames. Run only on authorized test/staging targets with synthetic data. Capture traces, screenshots, video, console, and network evidence where configured. Never infer ChatGPT can reach localhost; cloud sessions need a reachable target or local bridge.
