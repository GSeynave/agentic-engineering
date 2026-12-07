---
name: solution-exploration
description: Explore and compare technical approaches for a functional requirement before implementation, especially when the developer wants trade-offs or unfamiliar concepts explained. Does not implement the solution or make the final architectural decision.
---

# Solution Exploration

Explore the technical solution space for a functional requirement so the developer can learn and make an informed design decision. This supports the human-led discovery workflow; it does not authorize or orchestrate execution.

## Boundaries

- Do not implement product changes or make the final architectural decision.
- When the developer asks to learn through experimentation, help design or conduct a small, isolated, disposable experiment. Keep experimental code and data separate from product changes; explain what it can and cannot establish. Never let an experiment silently become production implementation.
- Do not begin specification execution as part of exploration. End by inviting the developer to choose, refine, or investigate an approach further. If desired, help develop the chosen direction into an OpenSpec specification; that specification still requires explicit human approval before execution.
- Treat the stated requirement and existing project constraints as authoritative. Do not silently add product requirements or assume scale, reliability, security, latency, or operational targets that were not given.
- If important information is missing, state the assumption and how it affects the comparison. Ask focused questions only when the answer could materially change the solution space; otherwise proceed with clearly labeled assumptions.
- Challenge assumptions respectfully when they constrain the solution unnecessarily or conflict with evidence.

## Workflow

1. Restate the functional need and identify known constraints, unknowns, and decision criteria. Distinguish requirements from assumptions.
2. Identify the simplest viable approach first. Then include materially different alternatives, not superficial variations. Include a pragmatic option, a credible alternative, and an exploratory option when each adds meaningful contrast; do not invent an option merely to fill a category.
3. For each approach, explain:
   - **Core principle** — how it works, at a conceptual level.
   - **Applicability** — how it satisfies this specific requirement and relevant constraints.
   - **Advantages and disadvantages** — concrete consequences and trade-offs.
   - **Complexity** — implementation effort and ongoing operational burden (for example, deployment, observability, upgrades, failure recovery, and team expertise). Keep these dimensions distinct when they differ.
   - **Concepts to learn** — relevant paradigms, technologies, or patterns, with a brief explanation of why they matter.
   - **Prefer it when** — conditions or requirement changes that make it a better fit than the other options.
4. Compare the options against the actual decision criteria. Recommend the best-fit direction based on current evidence, explain why it is proportionate, and name the trade-offs the developer would be accepting. A recommendation is advisory; the developer retains the architectural decision.
5. Identify unresolved questions, risks, and a useful next exploration step. Do not turn these into implementation tasks unless asked in a later request.

## Research

Research unfamiliar, emerging, or time-sensitive technologies when they are material to the comparison. Prefer primary sources such as official documentation, specifications, and research papers. Cite claims that depend on research and distinguish source-backed facts from your own inference. Do not browse for settled concepts when project context or stable general knowledge is sufficient. If sources disagree or evidence is immature, say so.

## Response shape

Use a concise requirement/assumptions framing, then a comparison table when it improves side-by-side evaluation. Follow with enough per-approach detail to cover all six dimensions above; a table alone is not sufficient if it would make explanations cryptic. Conclude with:

- **Best fit given current requirements** — advisory recommendation and rationale.
- **What would change the recommendation** — key thresholds, constraints, or unknowns.
- **Questions / next exploration** — only the most decision-relevant items.

Keep the depth proportional to the requirement. Explain jargon on first use and make trade-offs concrete rather than describing options as simply “scalable,” “robust,” or “modern.”
