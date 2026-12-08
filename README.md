# Agentic software engineering

This repository is the documentation and skill foundation for a reusable, provider-independent framework with two distinct workflows:

1. **Discovery:** a human-led process for exploring a functional requirement, learning about pragmatic and alternative technical approaches, challenging assumptions, and making an informed decision. It may include isolated learning experiments and specification authoring with OpenSpec. Recommendations do not constitute approval to execute.
2. **Execution:** a process that begins only when a human explicitly identifies an approved specification. Execution follows that specification and must not repeat discovery, invent requirements, or redesign the approved solution autonomously.

For personal projects, OpenSpec is the planned tool for developing specifications and the candidate source of specifications for execution. The intended execution workflow will retrieve and validate the human-designated approved specification, implement it using relevant skills, run deterministic quality gates, obtain independent review, verify requirements coverage, bound corrections, explain the outcome for learning and feedback, document the result, and wait for explicit human acceptance. Persistent engineering knowledge may be changed only after human approval.

## Current state

**Available now:** The `solution-exploration` skill provides guidance for comparing approaches and building technical understanding. It may support isolated experiments only when those remain separate from product implementation. The project instructions, README, and roadmap document the discovery and execution boundaries.

**Documented, not automated:** Discovery is human-led. The skill is not a discovery orchestrator, and OpenSpec is not integrated by this repository. OpenSpec can be used to author a specification, but human approval is still required before execution.

**Future automation:** There is currently no specification retrieval or validation, OpenSpec integration, implementation workflow, quality-gate runner, independent review, requirements-coverage verification, correction-loop enforcement, or completion orchestration. The roadmap distinguishes future capabilities from available guidance and documented workflows.

OpenSpec's native implementation workflow remains a separate execution-ownership question. A planned practical experiment will evaluate it before implementation ownership is assigned to OpenSpec or this framework. No formal normalized specification contract is planned unless a concrete integration need demonstrates its value.

See [project instructions](AGENTS.md) for the framework's constraints and [roadmap](ROADMAP.md) for the implementation sequence and status.

## Governance in practice

Start with the [governance rules](GOVERNANCE.md) for decision authority and the [report guide](REPORTS.md) for copyable Markdown. Reports describe what happened; they do not execute checks or grant permission.
