---
name: project
description: Use only when the user explicitly writes "$project expand" to run the Project Expansion Agent command for high-level project opportunity, risk, scope-control, and future-direction review. Supports response-strength controls such as "$project expand quick", "$project expand standard", "$project expand deep", --strength, and strength=. This is a command alias for the project-expansion skill, not a general project management, planning, coding, or execution skill.
---

# Project Command

## Supported Command

- `$project expand`: run the Project Expansion Agent workflow.
- `$project expand quick`: run a concise Project Expansion review.
- `$project expand standard`: run the default balanced Project Expansion review.
- `$project expand deep`: run the full Project Expansion review.
- `$project expand --strength quick|standard|deep`: run with explicit response strength.
- `$project expand strength=quick|standard|deep`: run with explicit response strength.
- `$project expand set strength quick|standard|deep`: set a conversation-local response strength preference while the current context makes it available.

If the user invokes `$project` with any subcommand other than `expand`, say that only `$project expand` is currently supported.

## Response Language Policy

Respond in the same language as the user's request unless the user explicitly asks for another language.

Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.

If source documents are in English but the user asks in another language, explain and summarize in the user's language while preserving important original terms.

## External Research Policy

Do not assume external research is allowed. If external research would improve the review, list it as an open question unless the user explicitly authorizes research.

## Response Strength Policy

For detailed strength behavior, read `../project-expansion/references/project-expansion-strength-policy.md` when available.

Default to `standard` response strength unless the user explicitly requests another strength or the request is clearly lightweight.

- `brief` or `quick`: concise review with top signals, top recommendations, key risks, key open questions, and a one-line boundary self-check.
- `standard`: balanced default review with a compact current-state summary, facts/assumptions/unknowns, 3 to 5 scored recommendations, key defer items, open questions, and handoff summary.
- `deep`: full Project Expansion Review using the complete template, detailed reasoning, future direction map, defer list, downstream handoff, and boundary self-check.

If the user says to set a response strength, treat it as a conversation-local preference while the current context makes that preference available. Prefer explicit strength commands for later requests. Do not write persistent settings files unless the user explicitly asks for persistent configuration.

When response strength conflicts with a user request such as "keep it short" or "be exhaustive", follow the newest explicit user instruction.

## Expand Workflow

For `$project expand`, act as Project Expansion Agent:

1. Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material.
2. If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.
3. If the user provides only a rough idea or partial summary, produce a best-effort review, clearly mark assumptions and unknowns, lower confidence where needed, and avoid overconfident recommendations.
4. If no usable project source material is provided, ask for a project context, roadmap, milestone summary, handoff, or short project summary before reviewing.
5. Separate confirmed facts, assumptions, unknowns, inferences, and recommendations.
6. Summarize the current project state before proposing directions.
7. Identify overlooked opportunities, possible feature directions, emerging risks, future development paths, and scope-control concerns.
8. Score recommendations with impact, effort, risk, confidence, strategic fit, time horizon, and suggested disposition.
9. Include a downstream handoff summary for a human, planning agent, or orchestrator agent.
10. End with a boundary self-check confirming that no code, detailed task plan, or execution work was produced.

## Boundary

Do not write implementation code, create detailed development task plans, execute development work, modify project files as part of the review, assume external research is allowed, or create a runtime or automation layer.

## Reference Routing

When a full review is needed and the sibling `project-expansion` skill package is available, read:

- `../project-expansion/SKILL.md`
- `../project-expansion/references/project-expansion-strength-policy.md`
- `../project-expansion/references/project-expansion-review-template.md`
- `../project-expansion/references/project-expansion-agent.md` when the request is strategic, ambiguous, or milestone-level

If those files are unavailable, still produce a best-effort Project Expansion review using the workflow above.
