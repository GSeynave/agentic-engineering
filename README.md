# Agentic software engineering

This repository is the foundation for a reusable, provider-independent framework for executing human-approved software specifications. Requirements analysis, brainstorming, technical design, and approval happen upstream; this framework must not repeat that process.

For personal projects, OpenSpec is the planned source of approved specifications. The framework is intended to retrieve and validate the designated specification, implement it using relevant skills, run deterministic quality gates, obtain independent review, verify requirements coverage, bound corrections, document the result, and wait for explicit human acceptance. Persistent engineering knowledge may be changed only after human approval.

## Current state

**Implemented:** This repository contains foundation documentation defining the framework's purpose, constraints, and planned milestones.

**Not implemented:** There is currently no specification retrieval or validation, OpenSpec integration, implementation workflow, quality-gate runner, independent review, requirements-coverage verification, correction-loop enforcement, or completion orchestration. The roadmap distinguishes these future capabilities from the documentation foundation.

OpenSpec's native implementation workflow remains an option. A planned practical experiment will evaluate it before implementation ownership is assigned to OpenSpec or this framework. No formal normalized specification contract is planned unless a concrete integration need demonstrates its value.

See [project instructions](AGENTS.md) for the framework's constraints and [roadmap](ROADMAP.md) for the implementation sequence and status.
