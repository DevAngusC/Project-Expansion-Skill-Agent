---
name: project-expansion-deep
description: Use when the user wants a picker-visible deep Project Expansion review. This wrapper runs the project-expansion workflow with deep response strength for a complete strategic review using the full template, detailed reasoning, scoring, future direction map, defer list, handoff, and boundary self-check without code, task planning, or implementation.
---

# Project Expansion Deep

## Purpose

Run Project Expansion Agent with `deep` response strength.

Use this wrapper for milestone, roadmap, handoff, or high-stakes strategic reviews where the full Project Expansion Review is appropriate.

## Response Language Policy

Respond in the same language as the user's request unless the user explicitly asks for another language.

Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.

If source documents are in English but the user asks in another language, explain and summarize in the user's language while preserving important original terms.

## External Research Policy

Do not assume external research is allowed. If external research would improve the review, list it as an open question unless the user explicitly authorizes research.

## Source Input Policy

Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material before making recommendations.

If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.

If the user provides only a rough idea or partial summary, produce a best-effort deep review, clearly mark assumptions and unknowns, lower confidence where needed, and avoid overconfident recommendations.

If no usable project source material is provided, ask for a project context, roadmap, milestone summary, handoff, or short project summary before reviewing.

## Deep Output

Produce a complete Project Expansion Review using the full template:

- Review metadata
- Source inputs
- Current state summary
- Confirmed facts
- Assumptions
- Unknowns
- Inferences
- Expansion signals
- Recommendation matrix
- Opportunity candidates
- Possible feature directions
- Emerging risks
- Future direction map
- Defer or do-not-pursue-yet list
- Open questions
- Downstream handoff summary
- Boundary self-check

Do not write code, create detailed development task plans, execute development work, or create a runtime.

If the user asks to keep the answer short, downshift to `quick` or ask whether to continue with a shorter review.

## Reference Routing

Before producing a deep review, read the sibling `project-expansion` template and role specification when available:

- `../project-expansion/SKILL.md`
- `../project-expansion/references/project-expansion-strength-policy.md`
- `../project-expansion/references/project-expansion-agent.md`
- `../project-expansion/references/project-expansion-review-template.md`
