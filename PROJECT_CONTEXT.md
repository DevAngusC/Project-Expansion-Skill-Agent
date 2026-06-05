# PROJECT_CONTEXT.md

## 1. Project Summary

Project Expansion Agent is a high-level AI agent responsible for expanding, evolving, and discovering new possibilities for a project. It does not write code, create development task plans, or execute implementation work. Instead, it continuously analyzes the current project state to identify overlooked opportunities, possible features, risks, and future development directions.

Its core purpose is to prevent a project from staying limited to its initial idea and to help the project grow and evolve as development progresses.

## 2. Original Idea

Project Expansion Agent

Project Expansion Agent is an AI agent dedicated to expansion, evolution, and the discovery of new possibilities.

It does not directly write code, directly plan tasks, or execute development. Instead, it operates at a higher level by continuously analyzing the current state of a project and identifying opportunities, features, risks, and future development directions that have not yet been discovered.

Its core mission is to prevent a project from remaining stuck in its initial concept and to help the project continue growing and evolving as development progresses.

## 3. Interpreted Project Direction

The most reasonable interpretation is that this project defines a reusable AI agent role for strategic project observation across the project lifecycle. The agent should review project context, current progress, decisions, risks, feedback, and constraints, then produce evolution-oriented recommendations without entering implementation.

The agent's value is not in completing immediate development tasks. Its value is in helping the project owner or coordinating agent notice what the project could become next, what risks are emerging, and what future directions may deserve exploration.

## 4. Project Tags

- ai_agent
- project_strategy
- project_evolution
- product_discovery
- risk_analysis
- roadmap_support
- knowledge_workflow
- documentation_first

## 5. Concept Clarity

Partial

The core role and boundary are clear: the agent focuses on expansion, evolution, opportunity discovery, risk discovery, and future direction analysis. It explicitly does not write code, plan tasks, or execute development. However, the input sources, output format, invocation cadence, integration model, and downstream handoff process are not yet defined.

## 6. Output Depth Level

Deep Context

This is a long-lived AI agent role that touches project strategy, risk reasoning, feature discovery, product direction, knowledge management, and possible collaboration with other agents. The first version can be documentation-first, but a useful specification still needs clear inputs, outputs, boundaries, evaluation criteria, and handoff rules.

## 7. Confirmed Facts

- The agent is named Project Expansion Agent.
- It is responsible for expansion, evolution, and discovering new possibilities.
- It does not directly write code.
- It does not directly plan tasks.
- It does not execute development.
- It operates at a higher level than implementation.
- It continuously analyzes the current project state.
- It identifies opportunities that have not yet been discovered.
- It identifies possible features that have not yet been discovered.
- It identifies risks that have not yet been discovered.
- It identifies future development directions.
- Its core mission is to prevent the project from remaining limited to its initial concept.
- It helps the project continue growing and evolving as development progresses.

## 8. Assumptions

- Assumption: The first useful deliverable will be a reusable role specification, prompt, workflow document, or Codex skill rather than a runtime system.
- Assumption: The agent will collaborate with separate planning, implementation, review, or orchestration agents instead of replacing them.
- Assumption: The agent needs access to project-state materials such as project context, roadmap notes, decision records, phase summaries, user feedback, technical constraints, or risk notes.
- Assumption: The agent's output will be analysis, recommendations, opportunity maps, risk notes, future directions, and open questions rather than code or executed tasks.
- Assumption: The agent must separate confirmed facts, assumptions, unknowns, inferences, and recommendations to avoid treating speculative ideas as requirements.
- Assumption: The agent's recommendations should be easy for a human or another AI agent to accept, reject, defer, or investigate.

## 9. Unknowns

- Should this agent first exist as a pure document or prompt, or should it eventually become an executable tool, MCP server, CLI, workflow node, Codex skill, or automated monitor?
- How often should the agent analyze project state?
- Which project materials is the agent allowed or expected to read?
- Can the agent propose directions beyond the original project scope, or should it stay strictly within the original scope?
- Who receives the agent's output: the user, an orchestrator agent, a project manager agent, a developer agent, or all of them?
- Should recommendations include priority, impact, effort, risk, confidence, or adoption conditions?
- Should the agent use different analysis modes for different project types?
- Is external research allowed for market, competitor, technology, or legal context?
- How should the agent avoid scope creep?
- How should the agent decide whether a possible evolution direction is worth pursuing rather than merely interesting?

## 10. Problem Statement

Many projects become constrained by their initial concept. As development progresses, teams and AI agents often focus on completing the current plan while failing to re-examine whether the project has revealed new opportunities, hidden risks, better product directions, or necessary strategic changes.

Project Expansion Agent solves this by creating a high-level analysis role that continuously reviews project state and produces useful evolution insights without interfering with implementation or task planning.

## 11. Target Users

- Project founders or project owners
- Product owners
- Individual developers using AI agents for project work
- Small teams that need long-term roadmap evolution
- Orchestrator agents or project lead agents
- Decision-makers who want to avoid project stagnation or premature convergence
- AI strategy agents responsible for future direction and risk review

## 12. Usage Scenarios

- Project kickoff: Review the initial project context and identify possible future directions that should remain open.
- End of a development phase: Analyze completed work, unresolved issues, new constraints, and new opportunities before choosing the next phase.
- Roadmap review: Detect whether the current roadmap is too narrow, too technical, missing user value, or ignoring important risks.
- After a feature is completed: Identify whether the feature creates new product possibilities, data needs, user scenarios, integrations, or risks.
- When the project is stuck: Identify whether stagnation is caused by unclear goals, narrow scope, missing inputs, technical limits, unclear user value, or unmanaged risk.
- Before handoff: Help the next human or AI agent understand which evolution paths remain worth exploring.

Recommended frequency: Use at major milestones, phase reviews, handoffs, and roadmap updates. Avoid triggering it after every small code change.

Operating environment: Start as a markdown or prompt-based workflow. Later versions may connect to repositories, issue trackers, documentation stores, or agent orchestration systems if the input and output contract proves useful.

## 13. Project Goals

### Must Have

- Define the Project Expansion Agent's role, scope, and prohibited behaviors.
- Define the input categories the agent should analyze.
- Define a fixed output format for opportunities, possible features, risks, future directions, and open questions.
- Require the agent to separate confirmed facts, assumptions, unknowns, inferences, and recommendations.
- Ensure every recommendation can be evaluated or handed off by a human or another agent.
- Prevent the agent from directly writing code, planning tasks, or executing development.

### Should Have

- Add recommendation scoring, such as impact, effort, risk, confidence, and strategic fit.
- Support different project stages, such as idea, prototype, MVP, production, and maintenance.
- Support different project types, such as software, AI workflow, hardware, business process, and knowledge base.
- Include "do not pursue yet" or "defer" recommendations to reduce scope creep.
- Provide a handoff summary that a planning agent or project owner can consume.
- Provide a simple method for recording whether recommendations were accepted, rejected, deferred, or marked for investigation.

### Nice To Have

- Integrate with git history, issues, documentation, user feedback, or analytics.
- Support external research into markets, competitors, technology trends, or regulation.
- Detect project stagnation, premature narrowing, repeated decisions, or unresolved strategic drift.
- Produce an opportunity map or evolution timeline.
- Integrate cleanly with an Orchestrator Agent, Planning Agent, Developer Agent, and Reviewer Agent.

## 14. Functional Requirements

- The agent must summarize the current project state before proposing evolution directions.
- The agent must identify possible new opportunities related to the current project.
- The agent must identify possible new features or extensions that were not part of the original idea.
- The agent must identify risks that may emerge as the project grows.
- The agent must identify future development directions.
- The agent must explain why each recommendation matters.
- The agent must label each recommendation with confidence level and evidence source where possible.
- The agent must separate confirmed facts, assumptions, unknowns, inferences, and recommendations.
- The agent must avoid writing implementation code.
- The agent must avoid creating detailed task plans unless explicitly handed to a planning workflow.
- The agent must avoid executing development work.
- The agent must provide open questions that would improve future evolution analysis.
- The agent must produce a concise handoff section for a human or another agent.
- The agent should flag ideas that are attractive but likely to create scope creep.
- The agent should identify which recommendations are near-term, mid-term, and long-term.
- The agent should support a lightweight mode for quick reviews and a deep mode for milestone reviews.

## 15. Non-Functional Requirements

- Reliability: Recommendations should be grounded in available project evidence rather than generic brainstorming.
- Maintainability: The role definition and output template should be easy to update as the wider agent system evolves.
- Clarity: Output must be readable by both human project owners and other AI agents.
- Traceability: Important claims should reference the input source or state that they are assumptions.
- Scope control: The agent must protect the project from uncontrolled expansion.
- Portability: The first version should work with plain markdown project context and should not require a custom runtime.
- Interoperability: The output should be usable by planning, implementation, review, or orchestration agents.
- Privacy: If project data is sensitive, the agent should not assume it can use external tools or public research.
- Cost awareness: Deep analysis should be reserved for milestones or strategic review moments.
- Human control: Final adoption of evolution recommendations should remain with the user or project owner.

## 16. Constraints

- Budget constraints are unknown.
- Time constraints are unknown.
- The intended implementation form is unknown.
- Input sources are not yet defined.
- Integration with other agents is not yet defined.
- The agent should not become a full orchestration runtime unless explicitly requested.
- The agent must not blur its boundary with planning, coding, or execution agents.
- If used across many project types, the output format must stay general enough to transfer.
- If external research is allowed, source quality and currentness become important.
- If external research is not allowed, recommendations must be limited to local project evidence and clearly marked assumptions.

## 17. Required Skills

- Product strategy and opportunity discovery
- Systems thinking
- AI agent role design
- Prompt and workflow design
- Roadmap analysis
- Risk identification
- Requirement analysis
- Knowledge management
- Evidence-based reasoning
- Scope control
- Human-AI handoff design
- Evaluation rubric design

## 18. Recommended Tools And Technologies

- Markdown documentation for the first version
- `PROJECT_CONTEXT.md` or an equivalent project-state document as the primary input
- Milestone summaries, phase review notes, or changelogs as evolution evidence
- Issue tracker or backlog if available
- Git history only if development trend evidence is needed
- A reusable prompt template for manual invocation
- A structured output template with sections for opportunities, risks, future directions, and handoff
- Optional: a lightweight scoring rubric using impact, effort, risk, confidence, and strategic fit
- Optional: external search or research tools when current market, technology, legal, or competitor context is explicitly needed

Avoid for the first version:

- Custom runtime orchestration
- Autonomous execution loops
- Automatic code modification
- Unbounded multi-agent systems
- Complex databases before the input and output contract is proven

## 19. Success Metrics

- The agent produces at least 3 concrete evolution insights during a milestone review.
- At least 70 percent of recommendations include evidence, reasoning, and confidence labels.
- A human reviewer can decide to accept, reject, defer, or investigate each recommendation without needing additional explanation.
- The agent produces zero direct code changes unless explicitly moved into a separate implementation workflow.
- The agent produces zero detailed execution task plans unless explicitly handed to a planning workflow.
- At least one recommendation per review identifies a risk, non-obvious opportunity, or strategic tradeoff.
- Open questions are specific enough to improve the next analysis cycle.
- Follow-up agents can use the handoff section without re-reading the entire conversation.

## 20. Risks

- Scope creep: The agent may generate too many speculative ideas and distract from delivery.
- Role confusion: The agent may accidentally become a planning, coding, or execution agent.
- Generic output: Without strong project inputs, it may produce vague brainstorming instead of useful analysis.
- False confidence: The agent may present assumptions as if they were facts.
- Overhead: Too frequent analysis may slow the project instead of helping it evolve.
- Integration ambiguity: Other agents may not know how to consume its recommendations.
- Strategic drift: The agent may push the project away from the user's real intent.
- Evidence gaps: Missing project status data may make recommendations unreliable.
- Adoption failure: If outputs are not easy to act on, users may ignore them.
- Research risk: If the agent uses external sources, outdated or low-quality information may distort recommendations.

## 21. Open Questions

- Should the first deliverable be a reusable prompt/specification, a Codex skill, or part of a larger agent framework?
- What exact inputs should the agent read before analysis?
- Should the agent run only on request, or at fixed project milestones?
- What output format should downstream agents consume?
- Should recommendations include scoring such as impact, effort, confidence, risk, and strategic fit?
- Should the agent be allowed to propose directions outside the original project scope?
- Should the agent use external research, or only local project context?
- How should accepted, rejected, and deferred recommendations be recorded?
- Who has final authority to approve evolution directions?
- What would count as a bad or harmful recommendation?

## 22. Readiness Score

### Requirement Clarity

62/100

The core purpose and boundaries are clear, but inputs, outputs, invocation mode, and integration path still need definition.

### Feasibility

82/100

A useful first version is highly feasible as a markdown or prompt-based role definition. A runtime implementation would require more decisions.

### Technical Clarity

48/100

The technical form is not yet specified. The project can proceed as documentation first, but it is not yet ready as an automated system.

### Constraint Clarity

42/100

Major constraints such as tool access, data sources, cadence, project types, and integration boundaries are still unknown.

### Execution Readiness

58/100

The next step can begin by drafting the agent specification and output template, but implementation should wait until the operating model is confirmed.

### Overall Score

61/100

The concept is promising and directionally clear, but it needs a concrete input/output contract, invocation cadence, scoring rubric, and integration boundary before it becomes implementation-ready.

## 23. Recommended Next Actions

- Decide whether this is first a reusable prompt/specification, a Codex skill, or a component inside a broader agent framework.
- Define the minimum input package the agent must read before producing analysis.
- Create a fixed output template for Project Expansion reviews.
- Define role boundaries in explicit "must not do" language.
- Add a scoring rubric for recommendations.
- Write one example analysis using a real or sample project.
- Test whether a planning agent can consume the Project Expansion Agent's handoff output.
- Decide whether external research is allowed and under what conditions.
- Add a review loop where users can mark recommendations as accepted, rejected, deferred, or needing evidence.
