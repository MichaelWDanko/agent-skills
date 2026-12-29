---
name: mvvm-state-review
description: Review Model-View-ViewModel ownership, including SwiftUI observation and lifetime. Use for MVVM state, binding, navigation or ViewModel changes, or explicit MVVM adoption assessments. Respect other architectures.
---

# MVVM state review

Use this skill for an existing MVVM application or when the user explicitly asks whether MVVM is appropriate. It applies to SwiftUI, .NET, Android, web, and other environments that use Models, Views, and ViewModels. Respect an established architecture when the project uses a different pattern. This skill gives a review method and does not authorize implementation, product changes, data mutation, commits, or publication.

## Read the project contract first

Consult any applicable project instructions, product requirements, architecture guidance and validation procedures before judging a boundary. Identify the project's actual View, ViewModel, Model, repository, service, and composition conventions. Treat project guidance as the source of local policy. Do not copy this skill's examples into a project contract.

When the project uses SwiftUI, read [SwiftUI observation and lifetime](references/swiftui.md) before assessing state ownership, observation, bindings, or task lifetime. Recheck the resulting behavior at handoff.

## Trace state before editing

Scope the review to the affected workflow and representative callers. For each mutable value, identify its source of truth, readers, writers, creation and retention lifetime, invalidation, and screen, window, account, or session scope. Classify it as durable domain state, a derived presentation value, or transient interaction state.

Trace the relevant loading, empty, ready, error, retry, selection, dismissal, navigation, and account or session replacement paths. Find state that can remain stale or represent an invalid combination. Check command entrypoints and background work when they publish results to the screen.

For example, an editor can present a local draft while the saved record belongs to a repository. Trace what happens to both values if the user cancels, saves, or receives an external update mid-edit. For a small fix, check only the affected state and callers.

## Apply MVVM without ceremony

- Models represent domain data. Locate intrinsic invariants where the project assigns them. Keep domain rules independent of the UI.
- Views render state and own local interaction such as focus, disclosure, animation, and temporary presentation controls. They do not duplicate business validation, persistence, network calls, or workflow sequencing.
- ViewModels own screen state, presentation transformations, and user intents. Check which validation and orchestration the project assigns here. Reuse existing domain operations and persistence boundaries when present. Avoid moving a shared rule into a single screen.
- Services and repositories own business operations, persistence, provider work, transactions, and recovery where the project places those responsibilities. Route ViewModel commands through those owners.
- Keep authoritative state in one place. A draft or projection is acceptable when its initialization, commit, invalidation, and reconciliation behavior are explicit.
- Keep independent screens and windows independent. Sharing a domain operation does not require sharing mutable ViewModel state.
- Construct state through the existing composition boundary. Avoid service locators, global mutable ViewModels, forwarding ViewModels, and protocols that add no meaningful contract.

Choose **keep**, **move**, **combine**, **extract**, or **separate** for each material state boundary. Compare the current design with the smallest plausible alternative. Explain the concrete benefit, tradeoff, preserved behavior, and evidence that could change the decision. Do not create a new type merely because a fragment has a name or a single caller.

## Check lifetime and ordering

Inspect observation ownership and instance recreation in the project's framework. A ViewModel task must follow the operation or identity it represents. Avoid tying it to a transient loading flag. Verify that closing a screen does not cancel accepted business work unless the contract says it should. Verify that account, session, item, and request identity are checked before an asynchronous result publishes or commits.

Exercise the ordering cases that apply, using controlled dependencies rather than sleeps.

- An older request finishes after a newer request and cannot overwrite it.
- Selection or account changes while a load is suspended and the old result cannot populate the new screen.
- A screen disappears after work is accepted and the work completes according to its contract.
- A retry after failure does not duplicate a side effect or leave stale presentation state.
- Two screens or windows retain independent selection and navigation state.

## Verify and hand off

Select checks by changed behavior. Use focused tests for state transitions and controlled failure or ordering cases. Use renders for appearance and interaction checks for focus, keyboard, navigation, selection, scrolling, accessibility, and dismissal. Report source inspection, automated results, runtime checks, and blocked evidence separately.

At handoff, state the chosen state owner, affected callers, behavior preserved, obsolete state or paths removed, retained compatibility with its reason, checks run, and remaining uncertainty. Review alone produces recommendations and does not grant implementation or publication authority.
