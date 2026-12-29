# SwiftUI observation and lifetime

Read this reference whenever the MVVM review touches SwiftUI state, observation, bindings, view identity, navigation, or asynchronous work.

## Choose the owner deliberately

- Use `@State` for value state owned by a View, such as disclosure, a temporary draft, or sheet presentation. Check `@FocusState` when focus must follow navigation or identity. Do not use it to hide a second authoritative domain value.
- Use `@StateObject` when a View creates and owns an `ObservableObject` for its lifetime. Use `@ObservedObject` when the object is created elsewhere and passed in. Check the actual construction site before changing either wrapper.
- For `@Observable` types, inspect `@State` ownership for reference-type models, `@Bindable` for bindings to an observed object, and environment injection for lifetime and scope. Observation does not establish actor isolation.
- Keep a ViewModel's state framework-neutral when practical. Put animation, focus, presentation controllers, and other UI effects at the View boundary or behind an injected capability.

## Preserve identity and observation

Read the declaration and representative callers before changing wrappers. Preserve the deployment target and observation strategy unless migration is in scope. For a migration, trace publishers, bindings and observation dependencies together. Verify which properties a View reads, which mutations trigger updates, and whether a View reconstruction recreates the ViewModel or repeats provider work. Keep stable list identity, selection, focus, scroll position, navigation path, and task inputs.

Check bindings for accidental write-through to durable data. An editable projection needs a clear draft, commit, cancel, and external-change policy. A binding that looks convenient must not bypass validation or persistence ownership.

## Treat tasks as owned work

Tie `.task(id:)`, task handles, and cancellation to the actual operation identity, such as a selected item, account or query generation. Do not key accepted save, send, delete, or cleanup work to a View's disappearance lifetime. Check what cancellation actually stops and whether a write already committed.

After every suspension that can invalidate an assumption, recheck identity or generation before publishing presentation state. Preserve the application's existing accepted-work and recovery contract.

## Verify SwiftUI-specific behavior

For changed state or observation, test the transitions that can reveal recreation or stale results.

- Navigate away and back without duplicate loading or reset state.
- Change selection or account while work is suspended.
- Open two windows or screens and change one selection.
- Close a View after accepted work and verify the completion contract.
- Exercise failed load, retry, empty state, and removal of the selected item.

Use previews or static renders for appearance. Use runtime interaction checks for focus, keyboard behavior, navigation, scrolling, animations, and window lifetime. A successful build or render does not prove observation or task behavior.
