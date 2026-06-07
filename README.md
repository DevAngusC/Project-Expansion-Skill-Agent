# Project Expansion Skill Agent

Project Expansion Skill Agent is a documentation-first AI agent package for reviewing a project at a strategic level and discovering what it could become next.

It helps identify overlooked opportunities, possible feature directions, emerging risks, future development paths, scope-control concerns, and strategic open questions. It is designed for project kickoff, milestone review, roadmap review, handoff review, and moments when a project feels too narrow, stalled, or over-focused on current implementation.

It does **not** write implementation code, create detailed development task plans, execute development work, or create a runtime system.

## What This Agent Does

Project Expansion Skill Agent reviews project context and produces structured expansion insight:

- Current project state summary
- Confirmed facts, assumptions, unknowns, and inferences
- Expansion signals across user value, product capability, workflow integration, data leverage, risk, ecosystem position, and operability
- Scored recommendations using impact, effort, risk, confidence, strategic fit, time horizon, and suggested disposition
- Opportunity candidates
- Possible feature directions
- Emerging risks
- Future direction map
- Defer or do-not-pursue-yet list
- Open questions for the next review cycle
- Downstream handoff summary
- Boundary self-check

## Core Boundary

This agent is intentionally strategic, not operational.

It may:

- Recommend directions
- Surface risks
- Identify expansion opportunities
- Frame product or project decisions
- Produce handoff summaries for humans or downstream agents

It must not:

- Write implementation code
- Create detailed development task plans
- Execute development work
- Modify project files as part of a review
- Treat assumptions as confirmed facts
- Assume external research is allowed
- Create or imply a CLI, MCP server, database, runtime, or autonomous loop unless explicitly requested

## Package Contents

```text
PROJECT_CONTEXT.md
CODEX_HANDOFF_PROMPT.md
PROJECT_EXPANSION_AGENT.md
README.md

prompts/
  PROJECT_EXPANSION_AGENT_PROMPT.md

templates/
  PROJECT_EXPANSION_REVIEW_TEMPLATE.md

examples/
  sample_project_context.md
  sample_project_expansion_review.md

codex-skills/
  project-expansion/
  project/
  project-expansion-quick/
  project-expansion-standard/
  project-expansion-deep/
```

## Codex Skills

This repository includes installable Codex skills.

### Main Skill

```text
$project-expansion
```

Use for a general Project Expansion review with configurable response strength.

### Command Wrapper

```text
$project expand
```

Use when you prefer command-style invocation.

### Picker-Visible Strength Wrappers

These exist because the `$` skill picker lists skill names, not subcommands:

```text
$project-expansion-quick
$project-expansion-standard
$project-expansion-deep
```

## Response Strength Levels

### Quick Or Brief

Use for lightweight checks or early idea scans.

Output includes:

- Short current-state summary
- Compact facts, assumptions, and unknowns
- Top expansion signals
- Top 3 recommendations
- Key risks
- Key open questions
- One-line handoff
- One-line boundary self-check

### Standard

Use as the default balanced review.

Output includes:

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

### Deep

Use for milestone reviews, roadmap reviews, high-stakes handoffs, or complete strategic reviews.

Output uses the full Project Expansion Review template and includes detailed reasoning, future direction map, defer list, handoff, and boundary self-check.

## Supported Commands

```text
$project-expansion quick
$project-expansion standard
$project-expansion deep
$project-expansion --strength quick
$project-expansion --strength standard
$project-expansion --strength deep
$project-expansion strength=quick
$project-expansion strength=standard
$project-expansion strength=deep

$project-expansion-quick
$project-expansion-standard
$project-expansion-deep

$project expand quick
$project expand standard
$project expand deep
$project expand --strength quick
$project expand --strength standard
$project expand --strength deep
$project expand strength=quick
$project expand strength=standard
$project expand strength=deep
$project expand set strength deep
```

`set strength` is a conversation-local preference while the current context makes that preference available. Prefer explicit strength commands for later requests. It does not create persistent configuration unless explicitly requested.

## Language Policy

The skills respond in the same language as the user's request unless the user explicitly asks for another language.

Project names, skill names, file paths, command names, scoring labels, and quoted source text should remain in their original form when precision matters.

If source documents are in English but the user asks in another language, the response should explain and summarize in the user's language while preserving important original terms.

## External Research Policy

External research is not assumed.

If market, competitor, technology, legal, or other external research would improve the review, the agent should list it as an open question unless the user explicitly authorizes research.

## Source Input Policy

Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material before making recommendations.

If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.

If the user provides only a rough idea or partial summary, produce a best-effort review, clearly mark assumptions and unknowns, lower confidence where needed, and avoid overconfident recommendations.

If no usable project source material is provided, ask for a project context, roadmap, milestone summary, handoff, or short project summary before reviewing.

## Installation For Codex

Copy the skill folders from `codex-skills/` into your Codex skills directory.

### Windows PowerShell

```powershell
Copy-Item -Recurse .\codex-skills\project-expansion "$env:USERPROFILE\.codex\skills\project-expansion"
Copy-Item -Recurse .\codex-skills\project "$env:USERPROFILE\.codex\skills\project"
Copy-Item -Recurse .\codex-skills\project-expansion-quick "$env:USERPROFILE\.codex\skills\project-expansion-quick"
Copy-Item -Recurse .\codex-skills\project-expansion-standard "$env:USERPROFILE\.codex\skills\project-expansion-standard"
Copy-Item -Recurse .\codex-skills\project-expansion-deep "$env:USERPROFILE\.codex\skills\project-expansion-deep"
```

### macOS Or Linux

```bash
mkdir -p ~/.codex/skills
cp -R codex-skills/project-expansion ~/.codex/skills/project-expansion
cp -R codex-skills/project ~/.codex/skills/project
cp -R codex-skills/project-expansion-quick ~/.codex/skills/project-expansion-quick
cp -R codex-skills/project-expansion-standard ~/.codex/skills/project-expansion-standard
cp -R codex-skills/project-expansion-deep ~/.codex/skills/project-expansion-deep
```

Restart or refresh Codex if the `$` picker does not immediately show the new skills.

## Use Outside Codex

The Codex skill wrappers are Codex-specific, but the agent itself is portable.

Use these files with other AI systems:

- `PROJECT_EXPANSION_AGENT.md`
- `prompts/PROJECT_EXPANSION_AGENT_PROMPT.md`
- `templates/PROJECT_EXPANSION_REVIEW_TEMPLATE.md`
- `examples/sample_project_context.md`
- `examples/sample_project_expansion_review.md`

The core workflow can be used in Claude Code, Cursor, Gemini CLI, ChatGPT, or a custom agent workflow by pasting the prompt and using the review template.

## Basic Workflow

1. Gather project context or an equivalent project summary.
2. Include the current project phase, goals, known constraints, risks, recent decisions, and user feedback if available.
3. Choose a response strength: `quick`, `standard`, or `deep`.
4. Run the corresponding skill or prompt.
5. Review recommendations as strategic decision candidates, not implementation tasks.
6. Hand accepted directions to a separate planning or implementation workflow.

## Example Invocation

```text
Use $project-expansion-standard to review PROJECT_CONTEXT.md for overlooked opportunities, risks, and future directions.
```

```text
$project expand deep
Read PROJECT_CONTEXT.md first and produce a full Project Expansion Review.
```

## Recommendation Scoring

Recommendations use these labels:

- Impact: `Low`, `Medium`, or `High`
- Effort: `Low`, `Medium`, or `High`
- Risk: `Low`, `Medium`, or `High`
- Confidence: `Low`, `Medium`, or `High`
- Strategic Fit: `Low`, `Medium`, or `High`
- Horizon: `Near`, `Mid`, or `Long`
- Suggested Disposition: `Accept`, `Investigate`, `Defer`, or `Reject`

Suggested disposition is a decision aid, not an execution command.

## Scope-Control Principle

This package intentionally limits picker-visible wrappers to:

- `quick`
- `standard`
- `deep`

Avoid adding more wrappers by default. Add another wrapper only when there is repeated user need, a distinct output contract, and low risk of cluttering the skill picker.

## Repository Version

Initial public release branch and tag:

```text
branch: v1.0
tag: v1.0
```

