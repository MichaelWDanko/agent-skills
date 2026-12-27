---
name: end-to-end-delivery
description: "Prepare a development objective or existing implementation plan for autonomous end-to-end execution. Use when the user wants an execution-ready plan and launch prompt, wants to reconcile a sprawling plan, or wants to reduce supervision before development begins. This skill prepares the assignment; it does not execute development."
---

# End-to-End Delivery

Prepare one clear development plan and one concise launch prompt that let an agent own the authorized outcome through implementation, review, validation, and handoff. Reuse an adequate existing plan. The deliverable is an assignment ready to execute, not the implementation itself.

## Establish the Assignment

Read the user's objective, any supplied plan or conversation decisions, applicable project guidance, and enough available context to check feasibility and dependencies. A repository or plan file is not a prerequisite. Inspect the checkout when relevant. Keep inspection proportional to the unresolved questions; do not restart a broad audit or reconstruct previous attempts unless needed or requested.

Resolve routine details from the conversation. Ask only for missing information that materially changes the outcome, product behavior, acceptance criteria, or authority. Continue independent preparation while waiting. Do not present unresolved material decisions as settled.

If the objective itself is unclear, first express the outcome and evidence in plain language. `goal-writer` can help when available, but is not required. Do not make the user repeat a goal that is already clear.

## Prepare the Plan

A plan may be expressed in the conversation, an issue, a document, or the launch prompt itself. Use the existing form when it is adequate; a separate file is optional.

If no plan is provided, derive a concise plan from the objective and available context. Use the areas below to identify what is missing, not as a mandatory questionnaire. Establish the necessary deliverables, dependencies, preserved behavior, validation, access or resources, and handoff. Resolve routine details yourself, state reasonable assumptions, and surface material unanswered decisions. Do not require the user to supply a plan before helping.

For an existing plan, check the same areas for gaps or contradictions rather than simply summarizing it. Keep the agreed decisions together:

- **Outcome and scope:** What must exist or work when finished, what behavior must remain, and what is excluded. Define progress by completed responsibilities and removed obsolete paths where relevant, not activity, test counts, or file size alone.
- **Completion evidence:** Which observations establish success and which checks are required. Separate functional, runtime, performance, and publication claims. Distinguish pre-existing failures from introduced regressions without automatically exempting either.
- **Work boundaries and dependencies:** Cover the full scope with meaningful outcomes. Let the implementing agent choose bounded changes from actual dependencies. Preserve mandatory ordering; avoid inventing a rigid task sequence or a catalog of future classes.
- **Decision and operational authority:** Record what the user has authorized, what the agent may decide, and which actions remain outside authorization. Consider likely builds, shared-app replacement, test-data mutations, and external actions only when relevant. Missing permission for a later action need not block independent authorized work.
- **Execution and validation:** Complete a responsibility, migrate necessary callers, review, validate, checkpoint, and continue. Use focused checks during changes, integration checks at useful boundaries, and required final qualification. Repeat successful checks only for changed code, failures, or a specific unresolved concern.
- **Handoff:** Define the requested final state, evidence summary, remaining limitations, and Git or publication boundary. A request to implement does not itself authorize every subsequent delivery action.

Reuse project guidance for procedures rather than copying it into the plan. Retain source context that explains a decision; remove duplicated rules and stale prescriptions without deleting still-applicable requirements. Propose material scope or acceptance changes explicitly. Do not weaken thresholds, substitute smaller workloads, or remove required checks to create a route to completion.

Honor an existing choice of plan location. Otherwise, share the plan in the conversation by default. If project guidance requires a saved plan, use its established location and link to the file. When a file is chosen, use the project's established location and update an existing authoritative plan where applicable. Do not create a document merely because the user asked for planning, or duplicate an adequate plan unless requested.

## Write the Launch Prompt

Produce one portable prompt that supplies the task-specific authority needed to execute the plan. Reference an existing plan only when the executing agent can access it. Otherwise include the essential plan decisions in the prompt so a fresh conversation can use it without missing context. Do not require a file or duplicate accessible background material. Keep the prompt under 4,000 characters unless the user specifies another limit.

The prompt should direct the executing agent to:

- Own the full agreed outcome through implementation, review, appropriate validation, and the requested handoff.
- Resolve routine implementation choices independently. Complete bounded changes and continue automatically across the authorized scope. Checkpoints record progress, not milestone approval requests.
- Repair or isolate introduced regressions before dependent work. Continue independent work when only part of the task is blocked; do not accumulate unrelated changes to appear productive.
- Reuse applicable evidence and record a concise resumable checkpoint: source state, completed and remaining scope, decisions, checks, blockers, and the next action. Verify the actual state after interruption.
- Ask only for material product or scope decisions, actions outside existing authorization, or external blockers requiring the user. Preserve permission already granted.
- Claim completion only when the agreed evidence supports it. Report limits honestly and leave the result in the specified delivery state.

Include the relevant project or working context, an accessible plan reference or the essential plan decisions, scope, and granted permissions. Do not leave permission placeholders in a prompt labeled ready to run. If a missing decision prevents a coherent assignment, label the prompt a draft and state the precise unresolved decision. Writing or invoking this preparation skill does not grant new operational authority or launch another agent.

## Finish Preparation

Check that the plan and prompt agree on outcome, scope, evidence, sequencing freedom, permissions, escalation, and handoff. A complete checklist is not sufficient if its requirements conflict.

Stop refining once those decisions are clear and the assignment is executable. Avoid adding hypothetical edge cases, another review cycle, or further planning merely to make the prompt longer.

Return the launch prompt first, with only necessary notes about decisions or limitations. If preparing the plan was the requested deliverable, include the concise plan in the conversation or link to its saved location when applicable. Preparing a launch prompt alone does not authorize implementation. If the active request already authorizes implementation after planning, complete preparation and continue under that authorization without asking again.
