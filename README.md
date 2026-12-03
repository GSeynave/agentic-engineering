# Agentic software engineering

This repository holds reusable engineering procedures. The foundation provides one [technical-design skill](.agents/skills/technical-design/SKILL.md) for turning a requirement into a proposal for human review. It does not retrieve tickets or run an implementation pipeline.

## Use the design skill

Codex in VS Code Agents is the reference environment. From the framework checkout, try:

> Use technical-design to assess the following requirement: [describe the change]. Inspect the relevant files, compare options, and recommend a design. Stop before implementation.

The procedure is Markdown: it does not depend on a particular model or IDE. In an application repository, use that application's architecture, conventions, and business rules as context. Keep that knowledge with the application, not in the shared skill.

For an initial reuse experiment, an agent with read access to both checkouts can be asked to read the skill at its full filesystem path and analyze the application in its own workspace. This is a proposed test, not the distribution mechanism. Automatic discovery across independent repositories is a [roadmap item](ROADMAP.md).

See [project instructions](AGENTS.md) for the rules governing changes to this framework.
