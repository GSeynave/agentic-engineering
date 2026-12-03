# Project Instructions

## Purpose
Build a reusable, provider-independent framework for executing human-approved software specifications.

## Current state
- This repository currently implements the documentation foundation only.
- Specification retrieval and validation, OpenSpec integration, implementation orchestration, quality gates, independent review, requirements-coverage verification, correction-loop enforcement, and completion handling are future capabilities, not available features.
- See [README.md](README.md) for the scope and [ROADMAP.md](ROADMAP.md) for milestone status.

## Execution boundary
- Begin execution only when a human explicitly identifies an approved specification. Initially, approval is established by that request; do not require or invent stored approval metadata.
- Treat the specification's requirements, specifications, design decisions, and implementation tasks as execution context where available.
- Do not repeat upstream requirements analysis, brainstorming, or technical design.
- Escalate missing, contradictory, or ambiguous requirements, and significant design changes, to the human. Do not invent requirements or redesign autonomously.
- Evaluate OpenSpec's native apply workflow through practical experiments before deciding whether implementation ownership belongs to OpenSpec or this framework.
- Three correction cycles are the initial proposed default. Enforcement and configuration are future work; unresolved issues after the limit must be escalated.
- Require explicit human acceptance before considering execution complete.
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
