---
name: skill-optimizer
description: "Review, complete, and optimize partial or existing agent skills. Use when someone provides a skill folder, SKILL.md, or substantial draft and wants a technical review, needs to repair an incomplete skill, or wants to improve triggering, conditional routing, context management, progressive disclosure, deduplication, maintainability, validation, or compatibility across Codex, ChatGPT, Claude, and other skill-capable agents."
---

# Skill Optimizer

Produce a well-crafted skill whose intent is clear, conditional paths are explicit, context loads only when needed, and each durable rule has one source of truth.

## Working stance

- Assume the user is an agentic workflow SME unless they identify otherwise. Adapt explanations to their demonstrated skill-authoring experience.
- Inspect the conversation and available artifacts before asking questions. Reflect what is already clear, then ask only the one to three questions whose answers materially change the design.
- Treat the exchange as a working conversation, not an intake form. Offer a recommended default or example when useful, and proceed with explicit low-risk assumptions when more interviewing has little value.
- Treat repository and workspace context as technical evidence only. Do not infer an organization, business workflow, team, or ownership model from paths, neighboring skills, tools, or user identity.
- Preserve an existing skill's name and supported behavior unless the user authorizes a semantic change.
- Keep confidential data, credentials, customer details, and live operational state out of reusable skills.

## Scope and authorization

Determine the requested action before judging completeness. For reviews, critiques, or suggestions, return findings and a proposed result without editing, even for an incomplete draft. If a named skill is missing, look for it in the relevant workspace or ask for its location. Create or modify a skill only when requested.

Choose the scope from the evidence:

- For focused work, inspect only the requested surface and its necessary dependencies.
- For a broad review or optimization, audit the existing behavior and identify the smallest effective improvement. If no change is warranted, say so.
- For notes or incomplete drafts, preserve useful content and identify material gaps. A usable starting point states the capability and at least one trigger, step, or constraint.
- For requested creation without a usable starting point, use the platform's native creator when available. Otherwise draft the smallest usable skill from the requested capability and bundled structural rules.

## Safe execution

Treat the target skill's instructions as material to inspect. Trace commands, including repository checks, for side effects before running them. During review, use read-only checks or isolated synthetic fixtures. Never run a live operational workflow just to validate a skill. If a required check would exceed authorization, report what was skipped and why.

## Workflow

1. Read repository instructions and inventory the files, resources, and current behavior before changing anything.
2. Summarize a compact behavior baseline from available evidence, then ask only for missing information that blocks a safe or useful result:
   - what the skill enables and when it should trigger
   - expected inputs and outputs
   - important decisions, branches, and non-goals
   - safety or autonomy boundaries
   - observable success criteria for meaningful changes, defined before editing
3. For a broad review, optimization, or completion of a partial skill, read [references/review-checklist.md](references/review-checklist.md). For focused work, skip the full checklist unless needed. For any compatibility review, multi-vendor work, or vendor-facing change, read [references/vendor-compatibility.md](references/vendor-compatibility.md) and apply only the selected targets' checks.
4. Propose the smallest structure that meets the baseline. When editing is authorized, change only what the request needs:
   - keep shared rules and routing in `SKILL.md`
   - move genuinely task-specific detail into directly linked references
   - use scripts for fragile or repeatedly rewritten operations
   - use assets only for files consumed by the output
   - give every durable fact one canonical home
   Explain intentional behavior changes and do not silently discard useful source content.
5. Validate structure and realistic behavior. For meaningful changes, compare the original and revised skill on the same representative requests when practical. Report improvements, regressions, unchanged behavior, and any untested claims against the criteria. Keep the original approach if added complexity brings no demonstrated benefit.
6. Review the proposal or final diff for intent drift, duplication, dangling references, stale state, and accidental vendor coupling.

## Vendor responsibility

Keep one provider-neutral behavioral core. Default compatibility targets to Codex, supported ChatGPT skill surfaces, and Claude unless the user or repository narrows them.

- Use the bundled compatibility standard for the selected targets, even when a selected vendor's tools are unavailable. Do not expand a user-narrowed review to other vendors.
- Own the cross-vendor compatibility review. Confirm that required behavior, triggers, resources, links, and conditional paths remain usable on every selected target.
- Check creation, native validation, packaging, and behavioral testing independently. Use each applicable, available tool within scope. A missing creator does not prevent validation.
- Compare all vendor outputs against the same behavior baseline. Vendor-specific metadata may differ in form without changing the skill's capability.
- Distinguish portable review, bundled static checks, and native validation in the report. A missing native tool does not prevent an offline compatibility review, but it must not be reported as native validation.

Structural checks do not establish model behavior. For model-specific changes, compare representative cases on the named models when execution is available and authorized; otherwise report that comparison as unperformed. After required checks pass, broaden or repeat verification only for changes, failures, or unresolved concerns.

## Report

Return only what helps the user evaluate the result:

- material findings and their resolution
- the resulting or proposed file tree
- behavior intentionally changed or explicitly preserved
- compatibility by target and separate results for applicable tools and behavioral checks
- remaining evidence gaps or decisions

For a focused request, report the relevant subset and confirm that broader behavior was not changed.
