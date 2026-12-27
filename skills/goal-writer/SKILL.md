---
name: goal-writer
description: "Turn weak, vague, or sprawling asks into one strong, portable, auditable goal prompt for AI agents. Use when the user wants to define or rewrite a goal, objective, task brief, success criteria, or review contract. Preparing a development plan and launch prompt for autonomous execution belongs to end-to-end-delivery."
---

# Goal Writer

Create a goal prompt that another AI agent can execute and audit. Treat a good goal as a compact contract: what should be achieved, what evidence proves it, what constraints matter, and what to do if completion is blocked.

## Workflow

1. Identify the user's rough intent, target agent or platform, available context, and desired output.
2. Resolve routine details from available context. Use the Clarifying Questions decision rule below for unresolved details. State harmless assumptions; do not infer permission for external actions or settle material product decisions by assumption.
3. Convert the ask into a concrete end state with visible evidence an agent can surface in the conversation.
4. Add constraints, boundaries, and non-goals so the agent has freedom to choose tactics without drifting.
5. Define how the agent should handle blockers, partial success, and uncertainty. For execution assignments, include the continuation rule from Goal Anatomy in the generated prompt.
6. Stop refining when the outcome, evidence, constraints, and decision boundaries are clear. Apply the response limit in Output Requirements before emitting the answer.
7. Output one ready-to-use goal prompt plus only the brief notes needed to explain material tradeoffs. Fold platform needs into the goal instead of making the user choose Claude, Codex, or review variants.

## Role and Handoff

This skill defines the assignment. It does not start the work described in its generated prompt.

For development goals, make these distinctions explicit when relevant:

- The desired outcome and evidence are separate from the implementation sequence. Let the implementing agent choose tactics within the agreed constraints.
- Preserve acceptance criteria, benchmark workloads, and required checks. Identify conflicting requirements or propose a change for the user to decide; do not quietly make the goal easier. Specify validation appropriate to the outcome. After required checks pass, expand verification only when new changes, failures, or unresolved concerns justify it.
- Use permissions already granted in the conversation. Preparing a prompt does not authorize live-data changes, publication, commits, merges, or pushes.
- Distinguish routine decisions from product decisions and actions outside authorization. Avoid both blanket permission and approval gates after every step.
- Report evidence proportionately. Prefer concise results and links over exhaustive logs; checks are evidence of the outcome, not the outcome itself.

If the user asks to prepare or reconcile a development plan for autonomous execution, that is the role of `end-to-end-delivery` when available. Hand off the agreed goal, evidence, boundaries, and unresolved decisions. Do not require a second skill for ordinary goal writing, duplicate an existing plan, or add a planning cycle when the assignment is ready.

## Goal Anatomy

Prefer this portable structure:

```text
Goal:
<One concise sentence naming the desired end state.>

Context:
- <Facts, files, systems, links, or background the agent should use.>

Success criteria:
- <Observable criterion 1.>
- <Observable criterion 2.>
- <Observable criterion 3.>

Evidence and review requirements:
- <Proof to report and underlying implementation, artifacts, or sources to inspect before claiming completion.>

Constraints:
- <Things that must remain true, must not change, or must be handled carefully.>

Completion and blocked handling:
- <When success is established, what work can continue if a step is blocked, and what missing decision, permission, or resource to report.>

Budget or stopping rule:
- <Optional turn, time, token, cost, or effort boundary.>
```

Context and budget are optional; omit other sections that add no value. Keep the final goal short enough to paste into another conversation, but specific enough that a separate evaluator or user can tell whether it is done.

For execution assignments, include this continuation rule, adapted to the authorized scope:

> Continue through the authorized scope without seeking approval at each checkpoint. Resolve routine choices from context. If one step is blocked, continue independent authorized work and report the specific decision, permission, or resource needed.

## Quality Bar

A strong goal usually has:

- One auditable end state, not a mood or broad direction.
- A verification surface, such as a test command, build result, artifact, checklist, source set, benchmark, empty queue, or final report.
- Constraints that prevent false success, such as preserving public API behavior, avoiding unrelated files, or labeling uncertainty.
- A bounded scope that gives the agent room to discover the path.
- A clear rule for blockers and partial completion.

Preserve user-supplied thresholds, budgets, and authorization. Do not invent numeric targets to make a goal measurable. Label proposed targets as proposals, not agreed acceptance criteria.

Avoid goals that merely say "improve," "clean up," "research," "make better," or "finish this" without saying what finished means.

## Clarifying Questions

Use these categories to check completeness. Ask up to three questions only when an unresolved detail materially changes the outcome, scope, acceptance criteria, or authorization and cannot be resolved from context. Otherwise, draft the goal using reasonable assumptions:

- Output: What artifact, decision, code change, report, plan, or answer should exist at the end?
- Evidence: How should the agent prove it is done?
- Constraints: What must not be changed, assumed, or overstated?
- Scope: Which files, systems, sources, users, or time period are in bounds?
- Risk: What should the agent do if it finds a blocker or conflicting evidence?

If asking questions, give the user a useful first draft too when possible. Mark unknowns with brackets so the user can fill them in.

## Universal Goal Design

Default to one platform-neutral goal. Do not ask the user to choose a platform. Do not emit separate Claude, Codex, and review prompts unless the user explicitly requests separate variants.

Make the goal work well in both transcript-evaluated and implementation-reviewed environments:

- Include transcript-verifiable proof: require the working agent to surface commands run, outputs observed, files changed, artifacts produced, sources checked, or blocker details in the conversation.
- Include implementation-review proof: require the agent to inspect the actual files, diffs, tests, logs, generated artifacts, or source evidence before declaring completion.
- Include a completion rule: the goal is not done until the evidence satisfies the success criteria and unresolved gaps are reported honestly.
- Include a stopping rule when the work could expand: use the user's time, token, cost, or scope limits. Distinguish a blocker to one step from a blocker to the whole goal; continue independent authorized work where possible. Do not invent a budget.

If the user explicitly asks for platform syntax, provide it only as a short usage note after the single goal, such as "For Claude, paste this after `/goal`." Do not rewrite the goal into a second version unless asked.

## Weak-to-Strong Patterns

Weak:

```text
Improve performance.
```

Strong, assuming the user supplied the 120 ms target and correctness-suite requirement:

```text
Goal:
Reduce p95 checkout latency below 120 ms on the local benchmark while keeping the correctness suite green.

Success criteria:
- The checkout benchmark reports p95 latency under 120 ms.
- The correctness test suite exits 0.

Evidence and review requirements:
- Benchmark command and final output.
- Test command and final output.
- Files or diffs inspected before claiming completion.

Constraints:
- Do not change public API behavior.
- Keep changes limited to the checkout performance path unless evidence shows another bottleneck.

Blocked or incomplete handling:
- If the benchmark cannot run, report the blocker, the attempted command, and the next concrete unblock step.
```

Weak:

```text
Research whether this paper can be reproduced.
```

Strong:

```text
Goal:
Produce the strongest evidence-backed reproduction assessment possible from the available paper, code, data, and local resources.

Success criteria:
- Inventory the paper's headline claims.
- Map each claim to available evidence or missing materials.
- Reproduce or approximate feasible claims with local checks.
- End with a report separating reproduced results, approximate support, blocked exact replay, and remaining uncertainty.

Evidence and review requirements:
- Sources inspected.
- Commands, notebooks, scripts, or calculations run.
- Claim-by-claim status table.

Constraints:
- Do not describe approximate trained replacements as exact reproduction.
- Be explicit about unavailable seeds, checkpoints, data, or implementation details.
```

## Output Requirements

When using this skill:

- Provide the ready-to-use goal prompt first.
- Produce one primary goal prompt by default.
- Do not ask the user to choose Claude, Codex, or review output types.
- Include platform-specific syntax or separate variants only when the user explicitly requests them.
- Keep the goal-writer response under 4,000 characters total, including the prompt, labels, notes, and usage guidance. This limit does not apply to the executing agent's eventual deliverable. Trim repetition, optional sections, and explanatory notes while preserving necessary success criteria, evidence requirements, and authorization boundaries. Honor an explicit user override of the response limit.
- Keep explanatory notes brief and separate from the prompt.
- Preserve the user's actual intent; strengthen weak input without silently changing the job.
