# Case Study 003 — Windows Temporary Profile

- **Technician:** Daniel A. Fregoso
- **Date:** December 24, 2026
- **Category:** Windows operating systems
- **Environment:** AI-assisted simulated IT support exercise
- **Workstation:** OFFICE-PC07
- **Status:** Resolved in simulation; monitoring recommended

## Reported issue

An employee reported missing desktop shortcuts, documents and personalized settings after signing into a Windows 11 Pro domain-joined workstation.

## Diagnostic findings

- The employee authenticated using the correct domain account, `CORP\atlas.smith` (fictional).
- Original files remained readable in `C:\Users\atlas.smith`.
- Windows loaded a temporary profile at `C:\Users\TEMP`.
- Event Viewer, Application log, User Profile Service Event ID 1511 confirmed temporary profile use.
- Event ID 1508 reported that Windows could not load the registry hive because the file was being used by another process.
- Resource Monitor (CPU > Associated Handles) identified `BackupAgent.exe` holding an open handle to `C:\Users\atlas.smith\NTUSER.DAT`.
- The authorized corporate backup process was stalled at 78% with no progress for over eight hours.

## Suspected cause

The stalled backup process was suspected of preventing Windows from accessing the original user registry hive. An open handle alone did not prove the cause, but the successful recovery after releasing it supported the hypothesis. The original reason for the backup stall remained unknown.

## Resolution procedure

1. Verify an independent backup, review the backup software recovery procedure and obtain authorization.
2. Gracefully restart the backup service rather than forcibly terminating the process.
3. Monitor the restarted backup until completion and verify backup integrity.
4. Confirm that the original NTUSER.DAT handle has been released.
5. Copy and verify any new files created in the temporary session into a safe recovery location before restarting.
6. Restart the workstation and have the employee sign into the original account.
7. Reconcile recovered files without overwriting existing documents.

## Validation results

| Test | Simulated result |
| --- | --- |
| Active profile | `C:\Users\atlas.smith` |
| Desktop and wallpaper | Restored |
| Documents and application preferences | Accessible/restored |
| New Event IDs 1508/1511 | None observed |
| Additional sign-in test | Passed |
| Controlled backup test | Passed |
| Employee confirmation | Normal operation restored |

## Follow-up recommendations

Investigate why the original backup job stalled, review backup logs and monitor subsequent scheduled backups. Escalate recurring failures to the responsible backup administrator.

## Lessons learned

- A temporary profile is not a backup or a separate user account.
- NTUSER.DAT stores the user's registry hive, loaded into HKEY_CURRENT_USER during sign-in.
- Event Viewer and Resource Monitor can help correlate profile errors with processes holding file handles.
- Protect files created in temporary sessions before signing out or restarting.
- Authorized, graceful service recovery and post-repair validation are important in enterprise environments.

## Training disclosure

This report documents an AI-assisted simulated incident. The workstation, account, backup agent, event details and repair outcomes are fictional training data. No production workstation or corporate backup service was modified.
