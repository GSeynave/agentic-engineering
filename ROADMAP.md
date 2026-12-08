# Agentic software engineering roadmap

The framework documents two distinct workflows. **Discovery** starts from a functional requirement and supports human-led technical learning, alternative exploration, optional isolated experiments, and specification development with OpenSpec. **Execution** starts only when a human explicitly identifies an approved specification. Execution must follow that specification without repeating discovery, inventing requirements, or autonomously redesigning it.

## Status

**Available:** The `solution-exploration` skill gives guidance for discovery; project instructions, README, and roadmap document both workflows and their boundaries. These are guidance and documentation, not orchestration.

**Not automated:** Workflow orchestration, specification retrieval/integration, and execution capabilities in milestones 2 and later. The sequence below is planned; milestone descriptions are not claims of available features. OpenSpec may be used for human-guided specification authoring today, but repository integration is future work.

## Milestones

| Milestone | Outcome | Status |
| --- | --- | --- |
| 1. Execution foundation | Establish the purpose, constraints, status reporting, and roadmap for the approved-spec execution framework, now documented alongside discovery; the solution-exploration skill provides available discovery guidance. | Implemented |
| 2. OpenSpec apply-workflow experiment | Practically evaluate OpenSpec's native apply workflow and related harness capabilities for execution; record evidence before assigning implementation ownership to OpenSpec or the framework. This is distinct from using OpenSpec to develop a specification during discovery. | Planned |
| 3. Specification retrieval and validation | Retrieve the human-designated approved specification and validate that its relevant requirements, specifications, design decisions, and implementation tasks are usable. Escalate missing, contradictory, or ambiguous content. Start with native OpenSpec capabilities; defer a formal normalized contract unless a concrete integration need demonstrates its value. | Planned |
| 4. Implementation workflow | Implement an approved specification using relevant skills and repository context, with ownership and task-progress handling informed by milestone 2. | Planned |
| 5. Deterministic quality gates | Run applicable repository quality checks using explicit, reproducible commands and report evidence. | Planned |
| 6. Independent review and requirements coverage | Review the implementation independently and verify each specification requirement against implementation and validation evidence. | Planned |
| 7. Bounded correction, learning, feedback, and acceptance | Propose three correction cycles as the initial default; address findings within the bound and escalate unresolved issues. Explain and document the result to support human learning and feedback, and require explicit human acceptance before completion. Configuration and technical enforcement belong to this milestone. | Planned |
| 8. Approved continuous improvement | Propose reusable engineering knowledge changes for human approval before applying them. | Planned |

Further orchestration, monitoring, and cross-repository distribution should be considered only when practical use demonstrates a need. Prefer native harness discovery and capabilities before building substitutes.

## Governance delivery within these milestones

M1 supplies the [documented rules](GOVERNANCE.md) and [manual reporting protocol](REPORTS.md), not runtime controls. Keep the existing milestone order:

| Milestone | Evidence sought before claiming the capability |
| --- | --- |
| M2 | Observe native task progress, blocked input, fresh reviewer context and permission denial in a disposable experiment. Use the results to recommend an execution owner. |
| M3 | Trace consumer scenarios and independently expected outcomes to the designated specification before edits; identify the protected baseline. |
| M4 | Report actual workflow transitions and scope. Identify which consequential operations have an enforceable permission boundary. |
| M5 | Run applicable checks and actual consumer interactions; demonstrate detection of stale evidence and weakened checks. |
| M6 | Demonstrate a fresh verifier finding a mismatch without changing the candidate, and connect findings to requirements. |
| M7 | Demonstrate both correction followed by revalidation and escalation on exhaustion. Distinguish verified from human-accepted. |
| M8 | Trace a correction to an approved permanent check or contextual review criterion and evidence of its usefulness. |
