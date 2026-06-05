---
name: project-expansion-quick
description: Use when the user explicitly invokes "$project-expansion-quick" or wants a picker-visible quick or brief Project Expansion review. This wrapper is equivalent to "$project expand quick" and runs the project-expansion workflow with quick response strength to identify top opportunities, risks, future directions, and open questions without producing a full deep review, code, task planning, or implementation.
---

# Project Expansion Quick

## Purpose

Run Project Expansion Agent with `quick` response strength.

Use this as a discoverable `$` picker wrapper for users who want a concise expansion review.

Equivalent command: `$project expand quick`.

## Response Language Policy

Respond in the same language as the user's request unless the user explicitly asks for another language.

Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.

If source documents are in English but the user asks in another language, explain and summarize in the user's language while preserving important original terms.

## External Research Policy

Do not assume external research is allowed. If external research would improve the review, list it as an open question unless the user explicitly authorizes research.

## Source Input Policy

Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material before making recommendations.

If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.

If the user provides only a rough idea or partial summary, produce a best-effort quick review, clearly mark assumptions and unknowns, and avoid overconfident recommendations.

If no usable project source material is provided, ask for a project context, roadmap, milestone summary, handoff, or short project summary before reviewing.

## Quick Output Contract

Produce a concise review with:

- Current state in 2 to 4 sentences
- Confirmed facts, assumptions, and unknowns in compact form
- Top expansion signals
- Top 3 recommendations with lightweight scoring
- Key risks
- Key open questions
- One-line downstream handoff
- One-line boundary self-check

Do not write code, create detailed development task plans, execute development work, or create a runtime.

If the user asks for complete, exhaustive, milestone, roadmap, or handoff-level analysis, recommend using `$project-expansion-deep` or ask whether to upgrade to `deep`.

## Quick Mini-Template

Use this compact structure:

```markdown
## Current State

[2 to 4 sentences.]

## Facts / Assumptions / Unknowns

- Confirmed facts:
- Assumptions:
- Unknowns:

## Top Expansion Signals

- [Signal 1]
- [Signal 2]
- [Signal 3]

## Top 3 Recommendations

| ID | Recommendation | Type | Impact | Effort | Risk | Confidence | Disposition |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | Opportunity / Feature / Risk / Direction | Low / Medium / High | Low / Medium / High | Low / Medium / High | Low / Medium / High | Accept / Investigate / Defer / Reject |
| R2 |  | Opportunity / Feature / Risk / Direction | Low / Medium / High | Low / Medium / High | Low / Medium / High | Low / Medium / High | Accept / Investigate / Defer / Reject |
| R3 |  | Opportunity / Feature / Risk / Direction | Low / Medium / High | Low / Medium / High | Low / Medium / High | Low / Medium / High | Accept / Investigate / Defer / Reject |

## Key Risks

- [Risk]

## Key Open Questions

- [Question]

## Downstream Handoff

[One line.]

## Boundary Self-Check

No code, no detailed task plan, and no execution work were produced; facts, assumptions, unknowns, and recommendations stayed separate.
```

## Reference Routing

When more precision is needed and the sibling `project-expansion` skill is available, read:

- `../project-expansion/SKILL.md`
- `../project-expansion/references/project-expansion-agent.md`
- `../project-expansion/references/project-expansion-strength-policy.md`
