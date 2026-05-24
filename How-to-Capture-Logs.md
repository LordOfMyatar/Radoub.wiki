# How to capture logs

Log files help diagnose issues. Each tool writes to a dedicated folder.

## Log locations

| Tool | Location |
|------|----------|
| **Parley** | `~/Radoub/Parley/Logs/` |
| **Manifest** | `~/Radoub/Manifest/Logs/` |
| **Quartermaster** | `~/Radoub/Quartermaster/Logs/` |
| **Fence** | `~/Radoub/Fence/Logs/` |
| **Relique** | `~/Radoub/Relique/Logs/` |
| **Trebuchet** | `~/Radoub/Trebuchet/Logs/` |

On Windows, `~` resolves to `C:\Users\YourUsername\`.

## Finding logs from the app

Every tool has two menu options for logs:

| Action | Menu location |
|--------|---------------|
| **Export Logs for Support** | Help > Export Logs for Support (zips every session log) |
| **Open Log Folder** | Help > Open Log Folder (opens the log directory in your file explorer) |

In Parley, these options live under **Settings > Logging** instead of Help.

## Which log to attach

- Logs are organized by session date and time.
- Find the session where the issue happened.
- Attach the most recent `.log` file to your GitHub issue.
- Or use **Export Logs for Support** to zip every session.

## Privacy note

Logs strip sensitive information like full file paths. If you spot something that shouldn't be in the logs, report it.

---

*Page freshness: 2026-05-24*
