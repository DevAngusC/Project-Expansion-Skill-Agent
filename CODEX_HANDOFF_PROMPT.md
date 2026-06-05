# CODEX_HANDOFF_PROMPT.md

## Handoff Prompt

```text
Read PROJECT_CONTEXT.md first.

Use it as the source of truth for the Project Expansion Agent direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, success metrics, and readiness score.

What has already been clarified:
Project Expansion Agent is a high-level AI agent responsible for expansion, evolution, and discovery of new possibilities for a project. It should continuously analyze the current project state and identify overlooked opportunities, possible features, risks, and future development directions. It must not directly write code, directly plan tasks, or execute development work.

What the next implementer should produce:
Create a reusable Project Expansion Agent specification and output template. The first version should be documentation-first unless the user explicitly asks for a runtime, automation, Codex skill, or multi-agent integration. The specification should define inputs, outputs, invocation cadence, role boundaries, scoring rubric, and handoff behavior.

Do not assume:
- Do not assume this agent should write code.
- Do not assume this agent should plan tasks.
- Do not assume this agent should execute development.
- Do not assume a runtime, CLI, MCP server, database, or autonomous loop is required.
- Do not treat assumptions in PROJECT_CONTEXT.md as confirmed facts.
- Do not assume external research is allowed unless the user confirms it.

Open questions:
- Should the first deliverable be a reusable prompt/specification, a Codex skill, or part of a larger agent framework?
- What exact inputs should the agent read before analysis?
- Should the agent run only on request, or at fixed project milestones?
- What output format should downstream agents consume?
- Should recommendations include impact, effort, confidence, risk, and strategic-fit scoring?
- Should the agent use external research, or only local project context?

Immediate next step:
Draft the Project Expansion Agent role specification and a fixed review output template, then run one example analysis against a sample or real project context to verify that the agent produces useful evolution insights without drifting into planning or implementation.
```

## Source Context

- Read first: `PROJECT_CONTEXT.md`
- Context status: Best-effort deep context created from the user's initial Project Expansion Agent description, rewritten in English to reduce bilingual interpretation drift.
- Open questions remain: Yes. Inputs, output format, cadence, integration path, scoring rubric, and external research policy still need confirmation.
