# Project Instructions

## Purpose
Build a simple, reusable, provider-independent foundation for two distinct software engineering workflows: human-led technical discovery and execution of human-approved software specifications.

## Current state
- This repository currently provides project documentation and the `solution-exploration` skill. The skill is available guidance; it does not automate or orchestrate a workflow.
- Discovery is a documented, human-led workflow supported by the skill: explore technical options, learn, challenge assumptions, optionally experiment in isolation, and use OpenSpec to develop a specification. OpenSpec integration/automation is not implemented.
- Execution automation is not implemented. Specification retrieval and validation, implementation orchestration, quality gates, independent review, requirements-coverage verification, correction-loop enforcement, and completion handling remain future capabilities.
- See [README.md](README.md) for the scope and [ROADMAP.md](ROADMAP.md) for milestone status.

## Discovery boundary
- Start discovery from a functional requirement. Explore pragmatic and materially different alternatives, explaining evidence, assumptions, trade-offs, complexity, and relevant concepts.
- Discovery is for learning and informed human decision-making; recommendations are advisory. The human decides whether and what to specify.
- Isolated experiments may be used for learning when appropriate. Keep them disposable and separate from product implementation; do not treat an experiment as approval to execute a specification.
- OpenSpec may be used by the human and agent to create or refine a specification. This does not itself approve execution.
- Do not begin execution until a human explicitly identifies the approved specification. Initially, that request establishes approval; do not require or invent stored approval metadata.

## Execution boundary
- Begin execution only when a human explicitly identifies an approved specification. Initially, approval is established by that request; do not require or invent stored approval metadata.
- Treat the specification's requirements, specifications, design decisions, and implementation tasks as execution context where available.
- Do not repeat discovery, requirements analysis, brainstorming, or technical design during execution. Treat approved requirements, specifications, design decisions, and implementation tasks as authoritative execution context.
- Escalate missing, contradictory, or ambiguous requirements, and significant design changes, to the human. Do not invent requirements or redesign autonomously.
- Evaluate OpenSpec's native apply workflow through practical experiments before deciding whether implementation ownership belongs to OpenSpec or this framework.
- Three correction cycles are the initial proposed default. Enforcement and configuration are future work; unresolved issues after the limit must be escalated.
- Require explicit human acceptance before considering execution complete.
- After implementation and validation, explain the technical outcome and relevant learning, invite feedback, and wait for explicit human acceptance before considering execution complete.
- Obtain human approval before modifying persistent engineering knowledge.

## Working principles
- Explain technical decisions and trade-offs.
- Request approval before architectural changes.
- Do not modify persistent engineering knowledge until the proposed change has human approval.
- Prefer deterministic automation over AI reasoning
  when reasoning is unnecessary.
- Keep solutions simple and cross-platform.
- Never claim validation without evidence.
- Never commit or push without authorization.
