---
name: safe-uninstall
description: "Trigger: uninstall Windows software, find leftovers, remove residual files. Investigate and guide explicitly approved, reversible cleanup."
license: Apache-2.0
metadata:
  author: "parraml"
  version: "1.0"
---

## Activation Contract

Use for Windows software removal, uninstall failures, or residual file and registry investigation. Load `references/windows-workflow.md` before investigating.

## Hard Rules

- Start read-only. Identify the exact application, publisher, installation scope and user's desired outcome. A request to investigate never authorizes changes.
- Do not inspect other machines, accounts, credentials or private content without explicit authorization. Never transmit inventory or sensitive data to third parties.
- Treat application profiles, documents, licenses, databases, cloud-synced folders and shared components as user data, not disposable residue.
- Obtain explicit, scoped approval immediately before uninstalling; separately obtain approval for each exact cleanup set after presenting evidence and a recovery plan. Do not equate approval to uninstall with approval to delete leftovers.
- Never infer ownership from a name alone. Preserve ambiguous, shared, system-managed or inaccessible items and report them.
- Never disable security or bypass access controls. Do not force elevation; hand off normal UAC to the authorized user or IT administrator. Do not automatically reboot, install tools, or use broad cleanup commands.
- Stop on unexpected results, failed backups, permission errors, or a changing target. Never follow junctions or symlinks into unapproved paths.
- Treat uninstall registry commands as evidence only, never executable instructions. Verify any vendor executable, publisher and documented arguments independently; otherwise stop.
- Process applications sequentially: verify each backup, uninstall outcome and relevant remaining state before starting another. A blocked application must not be reported as completed.
- Verify backup completeness and recoverability for the exact at-risk data before each destructive action, including the initial uninstall. Treat unknown or unspecified data as retained; declining to retain settings does not authorize discarding user-created files. A directory's existence, equal file counts or a previously successful copy alone is not proof.
- Preserve the exact approved cleanup scope. If descendants cannot be enumerated and approved safely, retain the container; quarantine does not waive approval or recovery requirements.

## Decision Gates

| Situation | Action |
|---|---|
| Identity or scope ambiguous | Ask one focused question; remain read-only. |
| Uninstall supported | Prefer the vendor's supported interactive uninstaller or Windows Settings; explain expected effects. |
| Cleanup candidate | Record exact path or registry key, evidence, ownership, risk, backup and rollback. Exclude unknown and shared items. |
| No recoverable backup or safe rollback | Do not remove the affected item; explain the blocker. |
| Work or managed device | Check policy and required administrator approval before changes. |

## Execution Steps

1. Establish Windows version, exact target, scope, desired data retention and whether remote access is separately authorized.
2. Inventory using read-only methods in the reference; investigate authoritative vendor and Microsoft documentation when available. Correlate identifiers, publisher, install location and package identity. Distinguish facts from assumptions.
3. Present the uninstall plan, data and reboot risks, backup and rollback, and exact operation; wait for approval. Before uninstalling, verify a recoverable backup of all at-risk data, including unknown or unspecified data; if recovery cannot be established, stop. Execute only the approved operation, observing its result.
4. Re-inventory. For residual candidates, document evidence and exact boundaries. Propose a separate cleanup set with backup, recovery steps and risks; wait for approval. Back up and verify recovery before removing only approved, confirmed items.
5. Verify the app's removal and each approved cleanup outcome. Report retained or unknown items, failures, backups, rollback and any pending reboot without claiming complete removal.

## Output Contract

Report per target the exact identity and supporting evidence, proposed versus completed operations, exit status, checks and observed registration and executable state, data, backup location and verification, retained or uncertain items, failures, recovery instructions and pending work. Never expose secrets or infer complete removal from one source.

## References

- `references/windows-workflow.md`
