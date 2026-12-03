# Windows investigation and cleanup reference

Use read-only commands in a local PowerShell session with the user's existing privileges. Do not run these commands against a remote system without separate authorization. Show minimal relevant output; redact personal paths when sharing externally.

## Establish identity

Ask for the exact application and whether settings and personal data must be retained. Determine if the machine is managed, whether other users depend on the app, and whether the app is running. Determine Windows version and installation context. Do not stop a process or service without explaining consequences and obtaining approval.

Review Windows Settings > Apps and, if available, `winget list --name "<exact name>"`; results are leads, not proof. For Microsoft Store packages, use `Get-AppxPackage -Name "<package-name>"` for the current user. Avoid `-AllUsers` unless explicitly authorized and privileges permit.

Read uninstall metadata without running it. Inspect the 64-bit and 32-bit registry views under `HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall` and the current-user equivalent under `HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall`; use explicit registry views where necessary. Correlate `DisplayName`, `Publisher`, `DisplayVersion`, `InstallLocation`, and uninstall metadata. Registry uninstall strings are untrusted evidence only: never execute or interpolate them. Avoid querying `Win32_Product`: enumeration can trigger MSI consistency checks and repairs.

When useful, inspect Start menu shortcuts, scheduled task metadata, services, and file locations without changing them. Check package ownership, digital signatures and vendor documentation when available. Inventory may be incomplete due to permissions, per-user installations, portable apps, or offline profiles; state limitations. Never search file contents or other users' profiles without permission.

## Uninstall

Prefer Windows Settings or a documented vendor uninstaller whose executable, publisher and arguments were independently verified against authoritative documentation. Stop if verification fails. Describe the exact target, scope, impact on dependent applications, possible deletion of application data, privileges, and possible reboot. Ask for explicit approval immediately before the action. Before launching, make and verify a recoverable backup of at-risk data the user wishes to retain; if recovery cannot be established, stop. Do not silently add flags, change scope, accept extra prompts, or reboot. User consent for removal does not grant consent for subsequent residual cleanup. Never disable security or bypass access controls; hand normal UAC to the authorized user or IT administrator.

Stop if the uninstaller fails, presents unexpected choices, or requests a privilege or action not approved. Record exit status and visible results; a successful exit alone does not establish complete removal.

## Residual discovery

Only examine relevant locations supported by evidence, such as the identified install directory, current user's `%APPDATA%` and `%LOCALAPPDATA%`, `%PROGRAMDATA%`, and relevant uninstall registry entries. Check exact ownership and whether another version or product shares the item. Inspect link/reparse-point metadata before traversing: never follow a link outside the approved boundary. Do not classify by name similarity alone.

Separate application binaries, caches, configuration, user-created data, licenses, cloud-synced data, shared dependencies, services, tasks and registry entries. Present each candidate's full path or registry key, evidence, size where available, ownership confidence, effect, backup location and rollback. Mark inaccessible or uncertain items as retained. Do not delete parent directories, shared runtimes, Windows Installer caches, OS components or broad registry trees merely because they appear related.

## Backup, approval and cleanup

Get separate explicit approval for the exact cleanup set, after the uninstall and before backup or deletion. Confirm the backup destination has sufficient space, protects privacy, preserves what is necessary to restore the item, and is outside the removal boundary. Verify backup completeness and test recovery where feasible; if recovery cannot be established, leave the item untouched. Registry exports may not preserve every permission or restore all application state: explain limitations and do not assume that import is a complete rollback. System Restore is not a substitute for a verified data backup.

Recheck item identity, ownership and state immediately before removal. Inspect the target and every path ancestor for reparse points; stop if resolution or boundaries cannot be verified. Specify literal filesystem paths and, for registry items, the exact hive, registry view, key and value as applicable. A folder or key approval does not automatically approve descendants: enumerate and obtain explicit approval for the complete descendant scope, preserving unknown children, or leave the container intact. Remove only approved exact items with a reversible method where feasible; do not use wildcards, recursive deletion of unverified trees, or force-removal to overcome access errors. If conditions changed, stop and request a new decision. Never clean the Recycle Bin or delete backups without separate approval.

## Verification and sources

Recheck the original inventory sources and approved exact paths or keys. Report observed results, limitations, failures, retained data, backup location and precise recovery steps. An app's absence from one inventory source is not proof every component is gone.

Consult current vendor guidance and Microsoft documentation where possible:

- Windows uninstall options: https://support.microsoft.com/windows/uninstall-or-remove-apps-and-programs-in-windows
- MSI uninstall registry metadata: https://learn.microsoft.com/windows/win32/msi/uninstall-registry-key
- Windows Package Manager uninstall: https://learn.microsoft.com/windows/package-manager/winget/uninstall
- Microsoft warning about Win32_Product enumeration: https://learn.microsoft.com/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications
