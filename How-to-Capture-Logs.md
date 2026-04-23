# How to Capture Logs

Log files help diagnose issues. Each tool writes logs to a dedicated folder.

## Log Locations

| Tool | Location |
|------|----------|
| **Parley** | `~/Radoub/Parley/Logs/` |
| **Manifest** | `~/Radoub/Manifest/Logs/` |
| **Quartermaster** | `~/Radoub/Quartermaster/Logs/` |
| **Fence** | `~/Radoub/Fence/Logs/` |
| **Relique** | `~/Radoub/Relique/Logs/` |
| **Trebuchet** | `~/Radoub/Trebuchet/Logs/` |

On Windows, `~` means `C:\Users\YourUsername\`.

## Finding Logs from the App

All tools have two menu options for accessing logs:

| Action | Menu Location |
|--------|---------------|
| **Export Logs for Support** | Help > Export Logs for Support (creates a zip of all session logs) |
| **Open Log Folder** | Help > Open Log Folder (opens the log directory in your file explorer) |

> **Parley note**: In Parley, these options are under Settings > Logging instead of Help.

## Which Log to Attach

- Logs are organized by session date/time
- Find the session where the issue occurred
- Attach the most recent `.log` file to your GitHub issue
- Or use **Export Logs for Support** to create a zip of all sessions

## Privacy Note

Logs are designed to strip sensitive information (like full file paths). If you see something that shouldn't be in the logs, please let us know.

---

*Page freshness: 2026-04-22*
