---
name: project-development-setup
description: Set up or reconcile development guidance for a new or existing software repository. Discover project conventions, requirements including Keystone when relevant, architecture, safe validation and task-specific reviews. Use for onboarding or auditing a repository. Skip routine feature work and machine configuration.
---

# Project development setup

Help a fresh contributor find the product rules, code owners and commands for a real change. Leave the repository useful to someone who has none of the author's personal configuration.

## Establish scope

Identify the target checkout, branch, local changes and any enclosing workspace or nested repository rules. For a setup review, return the proposed changes only. For an authorized setup, reconcile the requested files in place and preserve unrelated guidance and local edits. Creating a product, installing global skills, enabling accounts, publishing, and changing a user's harness are separate actions.

1. Inspect the README, existing agent instructions, documentation index, manifests, tests, build scripts and CI relevant to the requested area. In a multi-repository workspace, find the owners of client, service, data and shared contracts before deciding where guidance belongs.
2. Locate the authoritative product requirements. Keep existing contracts and approval rules. For a Keystone project, an explicit request for Keystone, or a stated preference for it, use [the Keystone procedure](references/keystone.md). Other projects can keep their existing issue, design or requirements system. Flag conflicts between documentation and behavior. An implementation detail or an old issue alone cannot establish an approved requirement.
3. Identify the actual conventions for state, workflows, persistence and integration boundaries. Apply the user's architecture defaults to new work where the project leaves a choice. Avoid imposing a new architecture on an existing application. For an empty repository, record only settled decisions and the next meaningful setup step.
4. Establish the supported build, test and runtime paths from current sources. Read scripts before proposing their use. Identify commands with side effects such as deployment, signing, installation, mutation of live data or replacement of a shared runtime. Distinguish commands inspected from checks run.

## Write only the missing guidance

Keep the README useful for contributors. Put concise routing and project-specific agent rules in the project's existing entrypoint. Follow any instruction to obtain approval before creating a missing file. When durable detail already has a home, link directly to it. Preserve hand-written content, reconcile outdated statements explicitly and make repeated setup produce no duplicate sections.

Include only facts that change a future decision. Typical examples include which spec governs a feature, which module owns a write, which platforms share a component, how to test a schema upgrade, and what needs separate authorization. Put secrets, private machine paths, local model choices and personal tool preferences outside shared repositories.

Use installed engineering skills where available. Describe the expected outcome and local evidence so a contributor can still follow the project without those skills. Avoid duplicating general skills into every repository. Create a project-specific procedure only when the project needs distinct knowledge. Preserve any requirement for independent review and surface unavailable capabilities explicitly.

## Verify the result

Walk a representative change from the entrypoint to the governing requirement, affected code and appropriate check. Try a smaller change to catch needless setup or review overhead. Verify paths and links from the installed location, reconcile contradictory rules, check the diff and confirm that another setup run would make no unnecessary edits. Report what changed, the commands actually exercised, unresolved decisions and any capability still unavailable.
