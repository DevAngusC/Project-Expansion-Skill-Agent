---
name: project-expansion-standard
description: Use when the user wants a picker-visible standard Project Expansion review. This wrapper runs the project-expansion workflow with standard response strength for a balanced review of opportunities, feature directions, risks, future paths, open questions, and handoff without code, task planning, or implementation.
---

# Project Expansion Standard

## Purpose

Run Project Expansion Agent with `standard` response strength.

Use this as the balanced default wrapper when the user wants useful detail without a full deep review.

## Response Language Policy

Respond in the same language as the user's request unless the user explicitly asks for another language.

Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.

If source documents are in English but the user asks in another language, explain and summarize in the user's language while preserving important original terms.

## External Research Policy

Do not assume external research is allowed. If external research would improve the review, list it as an open question unless the user explicitly authorizes research.

## Source Input Policy

Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material before making recommendations.

If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.

If the user provides only a rough idea or partial summary, produce a best-effort standard review, clearly mark assumptions and unknowns, lower confidence where needed, and avoid overconfident recommendations.

If no usable project source material is provided, ask for a project context, roadmap, milestone summary, handoff, or short project summary before reviewing.

## Standard Output

Produce a balanced review with:

- Compact current-state summary
- Confirmed facts, assumptions, unknowns, and inferences
- 3 to 5 scored recommendations
- Key opportunity candidates
- Key possible feature directions
- Key emerging risks
- Defer or do-not-pursue-yet items
- Open questions
- Downstream handoff summary
- Boundary self-check

Do not use the full 17-section deep template unless the user asks for `deep`, asks for a full review, or the project context is milestone-level and the user accepts the heavier output.

If the user asks to keep the answer short, downshift to `quick`. If the user asks for complete, exhaustive, milestone, roadmap, or handoff-level analysis, upshift to `deep` or ask whether to upgrade.

Do not write code, create detailed development task plans, execute development work, or create a runtime.

## Reference Routing

When more precision is needed and the sibling `project-expansion` skill is available, read:

- `../project-expansion/SKILL.md`
- `../project-expansion/references/project-expansion-strength-policy.md`
- `../project-expansion/references/project-expansion-agent.md`
- `../project-expansion/references/project-expansion-review-template.md`
