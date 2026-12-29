# Keystone projects

[Keystone](https://keystone.michaelwdanko.com/) records product requirements beside the code. Adoption may cover a single feature. A separate project can own a public API contract or release process. Preserve those responsibilities.

## Existing installation

Start with the project's own `KEYSTONE.md` and list the filenames under `feature-spec/`. Find the most specific affected namespace, read applicable active parents from the broadest to the most specific, then the target and relevant related specifications. Identify inherited requirements and explicit exceptions. A related link points to a dependency and does not imply inheritance.

Follow the project's declared conventions for future work. Under the upstream convention, unprefixed documents govern supported behavior. A `TODO.` document defines intended behavior and grants no implementation authority. When implementing an authorized TODO, reconcile the corresponding active document, applicable parents and related definitions. Promote it only after implementation and verification under the project's approval rules. Some projects keep future work solely in their tracker. Preserve that choice.

If setup is partial, identify the files and decisions that are missing. Never overwrite an existing map or create a second set of requirements from source alone. For a product change that contradicts an active contract, flag the conflict and follow its approval process before dependent work.

## New adoption

Propose adoption when requested or preferred. For provisioning, use a trusted copy of Keystone's [official setup prompt](https://github.com/MichaelWDanko/keystone-feature-spec/blob/main/agent-prompt.md) at the project's selected revision, or use the specified local framework checkout. Record the version or revision used. If unavailable, report the gap and continue independent project setup. Keep the upstream prompt authoritative for the file format and provisioning steps.

Present the product context, boundaries, proposed filenames, current versus intended behavior and requirements for confirmation before creating `KEYSTONE.md` or writing specifications. Respect existing approvals. Follow the prompt's instructions for existing and missing agent files. Keep setup separate from implementation.

## Check a contract

If the framework tools are available, run the matching revision's `scripts/validate_feature_spec.py` with the project's specification directory. Use `scripts/explain_feature_spec.py` with that directory and the target namespace to inspect inherited requirements. Select the intended-behavior option only where relevant. Review the resulting requirements against code and tests separately. Structural validation alone cannot establish product conformance.
