# General-purpose ChatGPT Agent Orchestration

A model-independent operating framework for coordinating product, research, design, engineering, QA, security, and release work through ChatGPT and connected tools.

This repository contains instructions and operating contracts, not an autonomous runtime. ChatGPT supplies reasoning and conversation; connected apps, MCP servers, Work/agent capabilities, and external execution environments supply tools.

## Start here
1. Connect the repositories and tools needed for the task to ChatGPT.
2. Open a ChatGPT Project or start a session with the relevant repository available.
3. Add [CHATGPT.md](CHATGPT.md) to Project instructions (or provide it as the session operating brief).
4. Ask the orchestrator to read relevant files under agents/, workflows/, and policies/.
5. State the outcome, target repository, constraints, and any remote actions explicitly authorized.

## Structure
- CHATGPT.md — entry-point instructions.
- agents/ — specialist role contracts.
- workflows/ — repeatable processes, including evidence-based architecture decision-making.
- templates/adr.md — architecture decision record template.
- templates/architecture-option-assessment.md — structured option comparison.
- policies/ — permissions, approvals, capability and safety rules.
- skills/ — reusable methods.
- templates/ — task brief and handoff formats.

## Principles
- Outcome-first orchestration; use only the roles and stages needed.
- Specialists are roles, not guaranteed separate model instances. ChatGPT may use a real subagent facility if available, perform a labelled role pass itself, or hand work to a connected tool. It must state what actually happened.
- Instructions do not create access to terminals, browsers, filesystems, credentials, or remote services.
- Separate planning, execution, review, and release.
- Least privilege, explicit authorization, auditable evidence, and human control.
- Repository-agnostic by default; project-specific constraints belong in the target project's own instructions.

## What this is not
Not a plugin, MCP server, coding runtime, CI runner, or background agent. It does not independently spawn agents or grant ChatGPT local computer access. Those capabilities must be supplied by the ChatGPT product surface and connected tools.

## Migration
The chatgpt-orchestration-v1 branch replaces the previous Copilot-first harness with neutral role contracts. The prototype skill is retained under skills/prototype/. Former .github/agents/ and .claude/agents/ definitions are removed from this branch.

See [Operating model](workflows/operating-model.md), [architecture decision standard](workflows/architecture-decision-making.md), and [tool capability policy](policies/tool-capabilities.md).
