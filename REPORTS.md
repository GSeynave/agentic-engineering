# Workflow reports

Use the smallest view that communicates the actual state under the [governance rules](GOVERNANCE.md). Replace placeholders; omit irrelevant rows, not unresolved findings. Lead with the next action and who must act. Keep text labels beside icons. A checklist shows stages, not percentage completion.

## What belongs in the conversation

Every conversational report starts with **Level 1 — Glance**: name the task, status and verdict, current stage, key observed results and blockers. End the glance with the next action, its owner and **Human intervention: none / required (exact action)**. It should make sense in a few seconds without the previous message. Prefer short lines over redundant headings or oversized tables.

Add **Level 2 — Understand** in chat only when a finding, blocker or human decision needs explanation. Give its impact, options and recommendation; do not repeat the glance.

Keep **Level 3 — Investigate** in a separate, inspectable evidence artifact wherever supported and authorized. Link the actual artifact for the reported candidate from chat; keep detailed execution logs with or referenced by the evidence, not in routine updates. Verify the reference is accessible before claiming preservation. If no separate artifact can be created or accessed within scope, say so and preserve the necessary traceability, commands, observations, replay steps and limitations in the conversation. Never substitute a placeholder link or an older candidate's evidence.

**Default attention budgets** (for updates worth sending):

| Report | Conversation budget |
| --- | --- |
| Routine progress | 1–3 lines |
| Request understanding | 5–8 lines |
| Successful stage | 3–6 lines |
| Verification or final acceptance | Compact summary, essential findings and evidence reference |
| Human decision | Enough information to make the decision |
| Critical authorization | No artificial length limit |

These are defaults, not caps: never omit important risks, blockers or limitations to fit them. Shorten the delivery, not the validation.

Put **❌ Failed** or **⛔ Blocked** in the glance view when applicable; never bury the only mention in the details. Prefer counts from actual results, with the denominator and any unexecuted checks identified. Use a percentage only for a measured quantity with a known denominator, never to estimate workflow progress. Use icons for meaning, not decoration.

For example, a review can finish with a blocking finding while the next action belongs to an agent: **Next: implementer — correct the finding within the authorized budget. Human intervention: none.** If the correction is not authorized, name the human decision instead. A verifier's verdict is not human acceptance.

## Choose one rendering mode

Select the mode automatically by the importance and complexity of the interaction. The table gives defaults; use the least expensive mode that adequately communicates the current state. If the selected skill or its renderer is unavailable, use portable Markdown. The attention budgets above apply in every mode.

| Interaction | Render with |
| --- | --- |
| Substantial independent verification, final acceptance, a complex architectural decision, critical authorization, or a consolidated milestone summary | HTML preview via the `html-preview` skill |
| Stage completion, quality gate results, measurable progress, or a compact verification summary | Native visual components via the `vscode-ui` skill |
| Routine execution, short progress updates, or simple information | Portable Markdown |

Show the glance in the conversation. If the report opens separately, link to it from the glance rather than reproducing the report in Markdown. Keep supporting evidence collapsed by default where supported; never collapse the verdict, blockers, next action, owner or required human intervention.

In visual modes, put the task and current state first. Use distinct, labeled metric cards for actual observed results, consistent spacing between groups, and a layout that stacks on narrow viewports. Pair state labels with semantic colors: green for verified success, orange for attention, red for critical risk or failure, blue for execution in progress. Omit decoration that does not aid comprehension.

Use the available renderers, not a custom UI framework. The same governance and evidence requirements apply regardless of renderer. A visual authorization request presents the decision; it does not grant authorization or enforce a permission boundary.

### Rendering cost management

Reserve HTML previews for substantial reports and important human interactions where a simpler view is insufficient. Reuse consistent layouts; avoid unnecessary HTML, CSS, decoration or duplicate representations. Reusable rendering templates and deterministic rendering are future optimization opportunities, not tooling to introduce during M1.

## When to report

| Event | Human-facing response |
| --- | --- |
| Request received | Ground the request before meaningful execution. Combine with the starting state if work is already authorized. |
| Stage started | 🔵 IN PROGRESS: stage, activity and next action. |
| Stage successfully completed | 🟢 SUCCESS: verified outcome, evidence and next step. Combine with the next transition when useful. |
| Routine technical operation | No separate update; retain execution logs. |
| Recoverable failure | When meaningful, report what failed, impact and autonomous correction under way. Preserve the failed result; report recovery only after revalidation. |
| Material ambiguity | 🟠 ATTENTION: ask the decision that unblocks the work. |
| Human acceptance needed | 🟠 ATTENTION: present the acceptance report; record SUCCESS only after explicit acceptance. |
| Correction budget exhausted | 🔴 CRITICAL: stop correction, show usage, unresolved findings, options and recommendation. Escalation is not permission to retry. |
| Consequential operation | 🔴 CRITICAL: request authorization before the effect. Do not treat silence as consent. |
| Execution terminates | Consolidate the actual final state, evidence, limitations and next owner. For stopped or failed work, state why; do not imply acceptance. Reuse an existing final report instead of duplicating it. |

**Native permissions:** Where possible, before invoking a tool likely to prompt, explain why it is needed, the intended operation and target, the expected prompt, impact and risks, and whether the recommended grant is narrow (for example, this operation only). Use ordinary context for routine tool access. For a consequential effect use the critical request below and distinguish what the native permission actually covers. The harness independently decides whether and how to prompt; do not promise a prompt or claim control over it.

## Copyable views

Use the relevant fields, not every row, in chat. Prefix each status line with the task identity alongside its label. For a routine update, condense the workflow view to the changed state, next owner and human input.

### Request understanding

```markdown
⚪ INFORMATION — Request understood: <objective>

**Next:** <first action> · **Human input:** <none / decision needed>

| Source and authority | Scope and constraints | Explicit exclusions |
| --- | --- | --- |
| <request or approved specification> | <authorized work and limits> | <outside scope> |

**Expected observable outcome:** <what the consumer should see>
**Planned validation:** <scenario, expected result and evidence>
**Material assumptions or ambiguities:** <item and impact, or none>
```

### Workflow state

```markdown
🔵 IN PROGRESS — <objective / current stage>

**Next:** <action and owner> · **Human input:** <none / exact need>
**Approved scope:** <reference and boundary>

- [x] ✅ Completed — <stage and evidence>
- [ ] 🔵 Running — <stage and current activity>
- [ ] ⚪ Pending — <stage not started>
- [ ] ❌ Failed — <operation and observed failure>
- [ ] ⛔ Blocked — <operation, blocker and unresolved finding>

| Quality gate / scenario | Actual result | Evidence or reason |
| --- | --- | --- |
| <name> | <passed / failed / not run / unavailable / unknown> | <output or explanation> |
```

### Successful stage

```markdown
🟢 SUCCESS — <verified stage, not overall acceptance>

**Next:** <action and owner> · **Human input:** <none / separate decision>
- [x] ✅ Completed — <scope and candidate state>

| Check or consumer scenario | Expected → observed | Evidence / replay |
| --- | --- | --- |
| <name> | <actual comparison and result> | <artifact or invocation> |

**Still pending / limitations:** <what this stage did not establish>
```

### Attention request

```markdown
🟠 ATTENTION — <decision or review needed>

**Human action / next:** <precise question>
**Context:** <stage, scope and why a decision is needed now>
**Options and trade-offs:** <A and consequence; B and consequence>
**Recommendation:** <choice and reason>
**Blocked:** <dependent work> · **Can continue:** <independent work or none>
```

### Critical authorization request

```markdown
🔴 CRITICAL — Authorization required: <operation>

**Human action / next:** <authorize this exact scope, choose an alternative, or decline>
**Operation and target:** <action, environment, resource/account/recipient and limits>
**Why now:** <objective and blocked work; effect not performed>
**Impact and risks:** <data, exposure, cost, or other consequences>
**Reversibility:** <what can and cannot be undone>
**Safer alternatives and trade-offs:** <preview, narrower action, human execution or decline>
**Recommendation:** <choice and reason>
**Permission boundary:** <expected prompt and scope, or human-operated route>
```

### Final acceptance

```markdown
🟠 ATTENTION — Acceptance requested: <candidate>

**Verdict / stage:** <verification outcome> · Awaiting human acceptance
**Verified:** <requirements and gaps> · **Gates:** <results or not run and why>
**Consumer execution:** <observed result> · **Independent verification:** <status or limitation>
**Findings:** <❌ Failed / ⛔ Blocked and impact, or none known> · **Corrections:** <used / limit or N/A>
**Evidence:** <accessible candidate-specific reference, or state why evidence follows inline>
**Next:** Human — <exact decision requested> · **Human intervention:** Required
```

**Understand (only as needed in chat):** Explain findings, impact, what remains blocked and relevant learning. Give the options (accept, request correction or defer), trade-offs and recommendation.

**Investigate (evidence artifact; inline only as fallback):**

```markdown
**Source and candidate:** <approved spec; commit or exact uncommitted snapshot>

| Requirement | Change | Scenario / expected | Check / result | Actual evidence | Verifier finding | Limitation |
| --- | --- | --- | --- | --- | --- | --- |
| <ref> | <diff ref> | <consumer journey and expectation> | <ref/status> | <observed result/link> | <ref/status> | <gap or none> |

**Evidence and replay:** <file:line references, actual commands or interactions and outputs; environment, prerequisites and inputs to reproduce>
**Verification limitations:** <what could not be checked and why>
```

If a required check is missing, report the gap rather than presenting it as passed. For a critical failure or exhausted budget, adapt the decision view with the CRITICAL label, the stop reason and recovery options; do not present it as an authorization request unless a consequential operation is actually proposed.
