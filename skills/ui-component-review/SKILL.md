---
name: ui-component-review
description: Review a new screen, shared UI component, or substantial layout or interaction change. Decide whether to reuse, extend, extract, or keep behavior local while preserving state ownership, native interaction, accessibility, and responsive behavior.
---

# UI component review

Use this skill for a new screen, shared component, substantial layout change, or interaction change. A small copy or style adjustment needs only a focused consistency check. Read the project `AGENTS.md`, design guidance, product requirements, and validation instructions first. Review alone does not authorize implementation, product changes, live data mutation, commits, or publication.

## Find the actual building blocks

Trace the affected screen, state owner, shared styles, components, and representative callers. Search both shared and feature-local implementations before proposing a new component. Check the interaction contract even when the names and appearance match. Record inputs, bindings, actions, state ownership, loading, empty, error, disabled, selection, confirmation, keyboard, focus, accessibility, window, and task behavior that matter to the change.

Choose one outcome for each material decision.

| Outcome | Use when |
| --- | --- |
| Reuse | An existing component already supplies the required appearance and behavior. |
| Extend | A coherent capability belongs to the existing component and remains valid for its callers. |
| Extract | Multiple callers share meaningful presentation or interaction behavior with a compatible contract. |
| Keep local | The behavior belongs to one screen or sharing would add unrelated modes, dependencies, or state. |

Compare the chosen outcome with a concrete alternative. Explain the update sites it removes, the cost it adds, and the caller differences it preserves. A shared file is not evidence of a shared contract. Avoid universal component hierarchies, unrelated boolean modes, hidden globals, copied state, and a protocol or ViewModel for every fragment.

## Preserve ownership and behavior

Keep presentation and native interaction in the UI owner. Route business validation, persistence, provider work, and complete workflows through existing ViewModels, services, commands, or repositories. If the same operation has multiple entrypoints, trace them to the common business owner and preserve each entrypoint's authorization and mapping rules.

When modifying or replacing a component, trace identity, selection, focus, scroll position, navigation, observation scope, and active work. Preserve stable item identifiers and task keys based on real inputs. Check other callers for changed defaults, state lifetime, and observation cost. Remove obsolete paths created by the change or give retained compatibility a concrete active reason.

## Check interaction and accessibility

Select checks that match the changed surface.

- Verify labels, roles, values, grouping, available actions, and state that is not conveyed by color alone.
- Check keyboard navigation, activation, dismissal, focus order, focus restoration, pointer or touch interaction, and native control semantics where supported.
- Check narrow widths, supported text sizes, truncation, overlap, action discoverability, light and dark appearances, semantic colors, and contrast as relevant.
- When motion changes, check reduced-motion behavior and whether completion remains understandable.
- Preserve independent windows and screens. Sharing a component must not couple their selection, navigation, or pending work.

Use static renders to establish appearance. Use runtime interaction checks to establish behavior. A screenshot does not prove keyboard, accessibility, focus, scrolling, or task behavior.

## Verify and hand off

Report the component decision, reused building block, representative callers, state owner, preserved interaction contract, accessibility and responsive checks, actual commands or tests, and remaining gaps. Keep architectural inspection separate from visual, interaction, automated, protocol, and live-provider evidence. Review is advisory and does not replace final diff review or product approval.
