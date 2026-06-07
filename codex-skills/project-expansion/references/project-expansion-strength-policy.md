# Project Expansion Strength Policy

## Purpose

Use this reference to keep Project Expansion response strength consistent across `project-expansion`, `project-expansion-quick`, `project-expansion-standard`, `project-expansion-deep`, and `$project expand`.

The strength setting controls output depth only. It does not change the agent boundary: do not write code, create detailed development task plans, execute implementation work, or create a runtime.

## Strength Levels

### Quick Or Brief

Use for lightweight checks, early idea scans, or when the user asks for a short answer.

Output contract:

- Current state in 2 to 4 sentences
- Compact facts, assumptions, and unknowns
- Top expansion signals
- Top 3 recommendations
- Key risks
- Key open questions
- One-line downstream handoff
- One-line boundary self-check

Do not use the full 17-section template unless the user explicitly asks for a full review.

### Standard

Use as the default balanced response strength.

Output contract:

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

### Deep

Use for milestone reviews, roadmap reviews, high-stakes handoffs, or when the user asks for a complete or exhaustive review.

Output contract:

- Use the full Project Expansion Review template.
- Include detailed reasoning, evidence labels, recommendation scoring, future direction map, defer list, downstream handoff, and boundary self-check.

## Recognized Commands

- `$project-expansion quick`
- `$project-expansion standard`
- `$project-expansion deep`
- `$project-expansion --strength quick|standard|deep`
- `$project-expansion strength=quick|standard|deep`
- `$project-expansion-quick`
- `$project-expansion-standard`
- `$project-expansion-deep`
- `$project expand quick`
- `$project expand standard`
- `$project expand deep`
- `$project expand --strength quick|standard|deep`
- `$project expand strength=quick|standard|deep`
- `$project expand set strength quick|standard|deep`
- `response strength: quick|standard|deep`
- `set response strength to quick|standard|deep`

If the user says to set a response strength, treat it as a conversation-local preference while the current context makes that preference available. Prefer explicit strength commands for later requests. Do not write persistent settings files unless the user explicitly asks for persistent configuration.

## Auto-Calibration Rules

- If the user asks to "keep it short", "quickly check", or "briefly review", use `quick` even if no explicit strength command is present.
- If the user asks for "standard", "balanced", or gives no explicit strength, use `standard`.
- If the user asks for "complete", "full", "exhaustive", "deep", "milestone review", "roadmap review", or "handoff review", use `deep`.
- If the user selects `standard` but asks for exhaustive detail, follow the newest explicit instruction and use `deep`.
- If the user selects `deep` but asks for a short answer, follow the newest explicit instruction and use `quick`.
- If the input is too sparse for the requested depth, still honor the requested strength but lower confidence, mark unknowns, and avoid overconfident recommendations.
- If external research would improve the review but is not explicitly allowed, list it as an open question instead of browsing or treating external assumptions as facts.

## Source Input Rules

- Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material before making recommendations.
- If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.
- If the user provides only a rough idea or partial summary, produce a best-effort review, clearly mark assumptions and unknowns, lower confidence where needed, and avoid overconfident recommendations.
- If no usable project source material is provided, ask for a project context, roadmap, milestone summary, handoff, or short project summary before reviewing.

## Scope-Control Rules

- Do not create additional wrapper skills for every review subtype by default.
- Prefer improving the existing `quick`, `standard`, and `deep` wrappers before adding new picker-visible skills.
- If a new wrapper is proposed, require a clear repeated user need, a distinct output contract, and low risk of cluttering the skill picker.
- Do not let response strength controls become a runtime configuration system unless the user explicitly asks for persistent configuration.

## Language And Source Handling

- Respond in the same language as the user's request unless the user explicitly asks for another language.
- Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.
- If source documents are in English but the user asks in another language, explain and summarize in the user's language while preserving important original terms.
- Do not assume external research is allowed. If external research is needed, ask or list it as an open question.
