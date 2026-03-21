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

1. Open **Help > About**
2. Click **Export Logs**

![Export Logs](images/Menu_ExportLogs.png)

## Which Log to Attach

- Logs are organized by session date/time
- Find the session where the issue occurred
- Attach the most recent `.log` file to your GitHub issue

## Privacy Note

Logs are designed to strip sensitive information (like full file paths). If you see something that shouldn't be in the logs, please let us know.

---

*Page freshness: 2026-03-19*
