---
name: service-ownership-review
description: Review business-service and application-boundary ownership before creating, splitting, merging or substantially expanding a service. Use for architecture reviews and refactors where workflows, state, dependencies, recovery or duplicated rules may cross owners.
---

# Service ownership review

Challenge whether the current design is the simplest maintainable structure for its actual workflows. Recommend keeping, combining, simplifying, separating or retiring boundaries based on ownership, lifecycle, dependencies and evidence. A review does not authorize implementation.

## Scope the review

Read the project's root guidance, architecture and requirements sources. Record the checkout, revision and relevant local edits. Start with the named service or workflow and follow its callers only as far as needed to explain ownership. A small fix within an established owner needs a focused check. It does not require an inventory of every service.

Treat a file, declared type, protocol, collaborator and independently owned service as different things. Do not count files or protocols as services. Preserve unrelated edits and use dated prior reviews as evidence only after verifying their claims against current source.

## Trace the complete workflow

For each material component, establish its plain-language purpose, actual responsibilities, construction sites, callers, dependencies, isolation, authoritative state, lifetime and failure handling. Trace preparation, validation, provider or external work, persistence, publication, cancellation, recovery and cleanup when applicable.

When multiple entrypoints expose one operation, trace each to the common business owner. Keep presentation, transport parsing, response encoding and surface-specific authorization at their edges. Common validation, sequencing, external work, persistence and domain state changes should have one owner where their contracts match. Preserve genuine differences in permissions, interaction, provider behavior, transactions, retention and recovery.

Follow declarations through implementations and failure paths. Check factories, runtime flags, conditional registration, tests, build references and durable compatibility before recommending retirement. Check dynamic and external consumers even when the reference count is zero.

## Compare ownership options

Compare the current design with the simplest plausible alternative using these questions.

- Who owns the complete workflow and prevents callers from missing a required step?
- Who owns authoritative state, and are there competing mutable copies?
- Which update sites must change together for a realistic future requirement?
- What exact rule, algorithm, mapping or orchestration becomes shared?
- Which authorization, transaction, cancellation, draining, actor or recovery boundaries must remain distinct?
- What performance effect is measured, expected or neutral?

Recommend the design that reduces coordination or risk with proportionate complexity. A separate service is justified by independent state or lifetime, distinct dependencies or failure handling, meaningful reuse, or a useful testing boundary. A necessary operation may be a function on an existing owner. A forwarding layer or similar code shape is not a benefit by itself.

Choose the language mechanism that fits the responsibility. Consider functions and values for stateless preparation, composition for independent collaborators, protocols for meaningful capability contracts or replaceable dependencies, inheritance for genuine specialization with a compatible lifecycle, and extensions for organizing one cohesive owner. Do not add a protocol, service, model or file for every function.

## Preserve safety and behavior

Keep authorization at the boundary that owns it. Preserve transaction scope, actor isolation, accepted-work lifetime, cancellation semantics, session retirement, durable identities and retry or recovery rules. Do not collapse unrelated responsibilities because they share a domain name.

For a proposed consolidation, identify old owners, new owner, affected callers, tests, wiring, configuration and documentation. Remove obsolete helpers, state, registrations, imports and tests in the same complete slice when implementation is authorized. Retain a path only for an evidenced active caller, test seam, migration contract or explicitly scoped transition with a retirement condition.

## Deliver the recommendation

Lead with the recommendation and confidence. For each material finding include evidence, consequence, proposed owner, benefit, cost, regression risk, missing evidence and focused verification. For a directory review, inventory every in-scope file, account for supporting types and include each component in a compact table. For a narrow change, include the decision in the normal handoff.

Walk through one realistic future change and name the update sites before and after. Include a small API sketch only when it makes ownership reviewable, and label an uncompiled sketch as illustrative. Separate source inspection, tests, builds, runtime checks and measurements. A successful build does not prove ownership or lifecycle correctness.

During authorized implementation, recheck the resulting structure, callers and retirement. Apply the project's validation and requirements procedures. Keep analysis, review and recommendation work separate from commits, merges, publication and unrelated cleanup.
