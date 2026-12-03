# Execution framework roadmap

The framework consumes specifications that have already undergone requirements analysis, brainstorming, technical design, and human approval. Its work begins with an explicit human request identifying the approved specification. It must not recreate the upstream discovery or proposal process.

## Status

**Implemented:** Milestone 1, the documentation foundation. The README, project instructions, and roadmap describe the execution boundary and planned work.

**Not implemented:** All execution capabilities in milestones 2 and later. The sequence below is planned; milestone descriptions are not claims of available features.

## Milestones

| Milestone | Outcome | Status |
| --- | --- | --- |
| 1. Execution foundation | Establish the purpose, constraints, status reporting, and roadmap for an approved-spec execution framework; retire the obsolete design-first skill. | Implemented |
| 2. OpenSpec workflow experiment | Practically evaluate OpenSpec's native apply workflow and related harness capabilities; record evidence before assigning implementation ownership to OpenSpec or the framework. | Planned |
| 3. Specification retrieval and validation | Retrieve the human-designated approved specification and validate that its relevant requirements, specifications, design decisions, and implementation tasks are usable. Escalate missing, contradictory, or ambiguous content. Start with native OpenSpec capabilities; defer a formal normalized contract unless a concrete integration need demonstrates its value. | Planned |
| 4. Implementation workflow | Implement an approved specification using relevant skills and repository context, with ownership and task-progress handling informed by milestone 2. | Planned |
| 5. Deterministic quality gates | Run applicable repository quality checks using explicit, reproducible commands and report evidence. | Planned |
| 6. Independent review and requirements coverage | Review the implementation independently and verify each specification requirement against implementation and validation evidence. | Planned |
| 7. Bounded correction, documentation, and acceptance | Propose three correction cycles as the initial default; address findings within the bound and escalate unresolved issues. Document the result and require explicit human acceptance before completion. Configuration and technical enforcement belong to this milestone. | Planned |
| 8. Approved continuous improvement | Propose reusable knowledge changes for human approval before applying them. | Planned |

Further orchestration, monitoring, and cross-repository distribution should be considered only when practical use demonstrates a need. Prefer native harness discovery and capabilities before building substitutes.
