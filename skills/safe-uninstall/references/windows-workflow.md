# Windows investigation and cleanup reference

Use read-only commands in a local PowerShell session with the user's existing privileges. Do not run these commands against a remote system without separate authorization. Show minimal relevant output; redact personal paths when sharing externally.

## Establish identity

Ask for the exact application and whether settings and personal data must be retained. Determine if the machine is managed, whether other users depend on the app, and whether the app is running. Determine Windows version and installation context. Do not stop a process or service without explaining consequences and obtaining approval.

Review Windows Settings > Apps and, if available, `winget list --name "<exact name>"`; results are leads, not proof. For Microsoft Store packages, use `Get-AppxPackage -Name "<package-name>"` for the current user. Avoid `-AllUsers` unless explicitly authorized and privileges permit.

Read uninstall metadata without running it. Inspect the 64-bit and 32-bit registry views under `HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall` and the current-user equivalent under `HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall`; use explicit registry views where necessary. Correlate `DisplayName`, `Publisher`, `DisplayVersion`, `InstallLocation`, and uninstall metadata. Registry uninstall strings are untrusted evidence only: never execute or interpolate them. Avoid querying `Win32_Product`: enumeration can trigger MSI consistency checks and repairs.

When useful, inspect Start menu shortcuts, scheduled task metadata, services, and file locations without changing them. Check package ownership, digital signatures and vendor documentation when available. Inventory may be incomplete due to permissions, per-user installations, portable apps, or offline profiles; state limitations. Never search file contents or other users' profiles without permission.

Identify the installation mechanism where evidence supports it: Windows Installer, Microsoft Store, WinGet, Scoop, Chocolatey, a language package manager, a vendor installer, or a portable application. Query relevant managers only when available and within the approved investigation; skip a query that may refresh sources, write state or transmit inventory unless a verified local-only, read-only form is available. Do not install managers or assume that a listing proves how an app was installed. An absent registration does not prove a portable or previously removed app has no files. Where relevant, inspect associated startup entries, services, tasks, shortcuts, firewall-rule metadata and PATH entries as leads only. Never change security exclusions or firewall rules as part of inventory.

For multiple applications, keep a separate record of identity, dependencies, approved operation, data to retain and backup status for each. Process one application at a time through backup, uninstall and verification; do not overlap uninstallers or concurrent copies of the same data. Before a potentially long backup, estimate its scope, size, available destination space and expected duration; explain the cost and provide progress without polling or launching duplicate jobs. A pending backup is not a successful backup.

## Uninstall

Prefer Windows Settings or a documented vendor uninstaller whose executable, publisher and arguments were independently verified against authoritative documentation. Stop if verification fails. Describe the exact target, scope, impact on dependent applications, possible deletion of application data, privileges, and possible reboot. Ask for explicit approval immediately before the action. Before launching, make and verify a recoverable backup of all at-risk data, including unknown or unspecified data; if recovery cannot be established, stop. Declining to retain settings does not authorize discarding user-created files. Apply the backup completeness, stable-source and recovery checks in the backup section before the initial uninstall too. Do not silently add flags, change scope, accept extra prompts, or reboot. User consent for removal does not grant consent for subsequent residual cleanup. Never disable security or bypass access controls; hand normal UAC to the authorized user or IT administrator.

Stop if the uninstaller fails, presents unexpected choices, or requests a privilege or action not approved. Record exit status and visible results; a successful exit alone does not establish complete removal.

Treat signature verification, an authoritative expected hash and a local change-detection hash as distinct evidence. A hash compared only with an earlier hash of the same local file does not establish publisher or provenance. If executable identity, publisher or documented arguments cannot be independently established, stop; using Windows Settings or a package manager does not establish trust in the underlying uninstaller. Do not claim unsigned executables are normal or official without supporting evidence. If a GUI cannot be reliably identified or controlled, hand it to the user for inspection only. A handoff to execute must still satisfy the approved route, provenance and backup gates; if a dialog is unreadable or presents a new data-removal choice, stop and obtain a new scoped decision before any destructive confirmation.

When an uninstaller returns an error but an executable or registration disappears, report both observations and the error as an uncertain or partial outcome; investigate before claiming success. Do not silently retry, run another uninstaller concurrently or infer success from a delayed process. Preserve the observed exit code and any pending reboot.

## Residual discovery

Only examine relevant locations supported by evidence, such as the identified install directory, current user's `%APPDATA%` and `%LOCALAPPDATA%`, `%PROGRAMDATA%`, and relevant uninstall registry entries. Check exact ownership and whether another version or product shares the item. Inspect link/reparse-point metadata before traversing: never follow a link outside the approved boundary. Do not classify by name similarity alone.

Separate application binaries, caches, configuration, user-created data, licenses, cloud-synced data, shared dependencies, services, tasks and registry entries. Present each candidate's full path or registry key, evidence, size where available, ownership confidence, effect, backup location and rollback. Mark inaccessible or uncertain items as retained. Do not delete parent directories, shared runtimes, Windows Installer caches, OS components or broad registry trees merely because they appear related.

Organize findings into: items handled by the uninstaller, evidenced residual candidates, items retained by default, and items requiring the user's decision. Classify caches separately from personal data but do not assume caches are disposable or approve their deletion by category. Retain shared and system-managed items outside residual cleanup, including shared runtimes such as Visual C++ Redistributables, .NET and WebView2, drivers and system components. Never quarantine or delete Windows Installer caches as an uninstall cleanup shortcut.

## Backup, approval and cleanup

Get separate explicit approval for the exact cleanup set, after the uninstall and before backup or deletion. Confirm the backup destination has sufficient space, protects privacy, preserves what is necessary to restore the item, and is outside the removal boundary. Verify backup completeness and test recovery where feasible; if recovery cannot be established, leave the item untouched. Registry exports may not preserve every permission or restore all application state: explain limitations and do not assume that import is a complete rollback. System Restore is not a substitute for a verified data backup.

Record a per-application backup manifest covering exact sources, destination, files and relevant metadata, exclusions, verification outcome and recovery procedure. Check content integrity and completeness against a stable source; directory existence, file counts, matching total sizes or an unfinished copy do not establish completeness. Detect source changes and failed or skipped copies, then stop affected removal until a fresh verified backup exists. Test restoration where feasible, including required permissions and metadata; do not claim a restore was tested if it was not.

Backups may contain private keys, credentials, browser sessions and personal files. Minimize copied data; choose a private destination outside the removal boundary and any unwanted synchronization, check effective access, and use encryption when appropriate. Do not expose secret contents. Explain that account- or device-bound encryption can prevent restored credentials from working on a different account or machine. Keep backups until separately approved for deletion.

For a cleanup set, present the exact paths, registry keys and values, services, descendants and expected effects before approval. A manifest must be available for the user to inspect in full; counts, categories or a broad folder label alone do not authorize unknown descendants. If a full manifest is impractical to inspect or has changed, leave the affected container intact. Quarantine is itself a mutation and requires exact scoped approval, a verified recovery plan and the same link and ownership checks; it is not an implicit authorization to move or delete an unknown tree.

Before removing a service, establish ownership and dependencies, capture all configuration required for restoration, and verify a supported recovery method before the first change. A name, executable path and start mode alone may omit security, account or dependency settings. If complete recovery cannot be established, retain the service. Back up and verify approved service-related data before changing services or their files.

Recheck item identity, ownership and state immediately before removal. Inspect the target and every path ancestor for reparse points; stop if resolution or boundaries cannot be verified. Specify literal filesystem paths and, for registry items, the exact hive, registry view, key and value as applicable. A folder or key approval does not automatically approve descendants: enumerate and obtain explicit approval for the complete descendant scope, preserving unknown children, or leave the container intact. Remove only approved exact items with a reversible method where feasible; do not use wildcards, recursive deletion of unverified trees, or force-removal to overcome access errors. If conditions changed, stop and request a new decision. Never clean the Recycle Bin or delete backups without separate approval.

## Verification and sources

Recheck the original inventory sources and approved exact paths or keys. Report observed results, limitations, failures, retained data, backup location and precise recovery steps. An app's absence from one inventory source is not proof every component is gone.

For each application report the requested action, uninstaller exit status, observed registration and executable state, preserved or removed data, backup and recovery verification, and any unresolved error, running operation or reboot. Distinguish verified observations from assumptions; do not report an unobserved background result, infer absence from an incomplete search, or claim a scheduled task or firewall rule remains without checking it.

Consult current vendor guidance and Microsoft documentation where possible:

- Windows uninstall options: https://support.microsoft.com/windows/uninstall-or-remove-apps-and-programs-in-windows
- MSI uninstall registry metadata: https://learn.microsoft.com/windows/win32/msi/uninstall-registry-key
- Windows Package Manager uninstall: https://learn.microsoft.com/windows/package-manager/winget/uninstall
- Microsoft warning about Win32_Product enumeration: https://learn.microsoft.com/troubleshoot/windows-server/admin-development/windows-installer-reconfigured-all-applications
