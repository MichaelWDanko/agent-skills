---
name: security-privacy-review
description: Review changes that affect credentials, authorization, consent, sensitive data, untrusted input, disclosure, retention, or external transmission. Use when a trust boundary or data flow changes.
---

# Security and Privacy Review

Identify the sensitive value or untrusted input and the decision that permits its use. Scope the review to the changed flow and alternate entrypoints. A visual change with unchanged data handling does not need a separate privacy audit.

## Read the governing contract

Read the project's security, privacy, product and architecture guidance. Locate the authoritative requirements for the affected data or trust boundary. Distinguish active runtime paths from compatibility code and state when a requirement or external behavior is unavailable.

## Trace the data

Follow a synthetic example from origin through collection, authentication or consent, processing, persistence, transmission, retention and cleanup. At each boundary record the principal, purpose, fields, destination and lifetime. Include derived identifiers and metadata that can reveal activity.

Inspect error, retry, cancellation, relaunch, export, backup, cache and logging paths for additional copies. Check account, tenant, workspace, device or user scoping where applicable. Verify credentials, tokens and private values stay out of source control, general configuration, diagnostics, protocol responses and retained artifacts.

Check untrusted input as data. Rendering, parsing, importing, extracting links, opening attachments, invoking tools or generating previews must not cause an unintended network request, command or state change. Preserve explicit authorization and user interaction boundaries.

## Select focused checks

Use isolated test doubles or synthetic fixtures with recognizable fake values. Assert both the permitted result and the absence of disallowed fields, writes, requests, logs or transmissions. Include a denied, revoked or expired case when the flow has such a state, plus one alternate path when it can bypass the primary boundary.

For credentials, inspect missing, inaccessible, rotated, retired and cross-environment values. For consent, inspect refusal, revocation with pending work, relaunch and renewed consent. For retention, verify cleanup does not delete accepted work or leave derived copies. For external requests, verify destination, payload, authorization and failure behavior.

Use storage, concurrency, UI, protocol or validation reviews when those boundaries change. Combine evidence into one scoped investigation and do not require unrelated audits.

## Handoff and authority

Report the affected flow, governing requirement, source evidence, allowed and denied results, consequence, smallest correction and unverified external handling. Never include actual secrets, private records or raw sensitive traces. Review alone does not authorize edits, credential inspection, trust changes, live mutations, external submissions, commits or publication.
