# agent-skills

Open-source, reusable AI agent skills. Each skill includes a portable `SKILL.md` and any files it needs.

This repository contains no Passport-only skills. Those remain in the private `pp-agent-skills` repository, which keeps the original commit history.

## Skill library

### Planning and delivery

| Skill | Use it to |
| --- | --- |
| [goal-writer](skills/goal-writer/SKILL.md) | Turn a broad request into a clear goal with measurable success criteria. |
| [end-to-end-delivery](skills/end-to-end-delivery/SKILL.md) | Prepare a development plan and launch prompt for an agent to execute. |
| [principal-plan-review](skills/principal-plan-review/SKILL.md) | Get an independent review of a high-risk plan before coding begins. |
| [github-issue-creation](skills/github-issue-creation/SKILL.md) | Identify the target repository and create a GitHub issue. |
| [conventional-commits](skills/conventional-commits/SKILL.md) | Write a commit message that matches the staged changes. |
| [tether-release](skills/tether-release/SKILL.md) | Prepare and publish Tether iOS releases through TestFlight or the App Store. |

### Engineering

| Skill | Use it to |
| --- | --- |
| [feature-refactor](skills/feature-refactor/SKILL.md) | Restructure a feature while preserving behavior and retiring obsolete code. |
| [service-ownership-review](skills/service-ownership-review/SKILL.md) | Decide which service should own a workflow and when to split or combine services. |
| [mvvm-state-review](skills/mvvm-state-review/SKILL.md) | Check who owns screen state, bindings and navigation in an MVVM app. |
| [ui-component-review](skills/ui-component-review/SKILL.md) | Decide when to reuse or extract a UI component and check accessibility. |
| [concurrency-lifecycle-review](skills/concurrency-lifecycle-review/SKILL.md) | Check what happens when tasks overlap, finish late or get cancelled. |
| [data-storage-review](skills/data-storage-review/SKILL.md) | Check query costs, indexes, migrations and recovery after interrupted writes. |
| [security-privacy-review](skills/security-privacy-review/SKILL.md) | Trace sensitive data and check permissions, disclosure and retention. |
| [performance-investigation](skills/performance-investigation/SKILL.md) | Reproduce a slowdown and profile the workload to find its cause. |

### Projects and tools

| Skill | Use it to |
| --- | --- |
| [agent-project-creation](skills/agent-project-creation/SKILL.md) | Set up a dedicated project for scheduled or automated agent workflows. |
| [project-development-setup](skills/project-development-setup/SKILL.md) | Document how to build, test and work within a repository’s conventions. |
| [setting-up-local-models](skills/setting-up-local-models/SKILL.md) | Organize local model servers with start, stop and status scripts. |
| [skill-optimizer](skills/skill-optimizer/SKILL.md) | Review a draft or existing skill and improve its triggers and instructions. |

### Writing and meeting notes

| Skill | Use it to |
| --- | --- |
| [write-like-michael](skills/write-like-michael/SKILL.md) | Draft and edit articles and website copy in Michael’s voice. |
| [bear-meeting-note](skills/bear-meeting-note/SKILL.md) | Format a Bear meeting note with attendees, tags and next steps. |
| [meeting-source-detector](meeting-sync-work-skills/meeting-source-detector/SKILL.md) | Find meeting materials in Google Calendar, Google Docs and Granola for Hermes. |
| [meeting-bear-sync](meeting-sync-work-skills/meeting-bear-sync/SKILL.md) | Create or refresh Bear notes from Hermes meeting data while preserving sync metadata. |

## Layout

```text
agent-skills/
├── meeting-sync-work-skills/
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md
│       ├── agents/       (optional)
│       ├── assets/       (optional)
│       ├── references/   (optional)
│       ├── scripts/      (optional)
│       └── templates/    (optional)
├── scripts/
│   ├── skill_lib.py
│   ├── link-skills-to-claude.py
│   ├── link-skills-to-codex.py
│   └── generate-skill-files.py
└── AGENTS.md
```

## Scripts

All scripts use Python 3.8+ and the standard library.

```bash
python3 scripts/link-skills-to-claude.py
python3 scripts/link-skills-to-codex.py
python3 scripts/generate-skill-files.py
```

The link scripts are safe to rerun. The generator writes local `.skill` bundles to `claude-skill-files/`, which Git ignores.

When adding, renaming or removing a skill, update the library in the same change. See [AGENTS.md](AGENTS.md) for authoring and packaging rules.
