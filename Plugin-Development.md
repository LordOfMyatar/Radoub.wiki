# Plugin Development

Create Python plugins that extend Parley's functionality.

---

## Overview

Plugins run as isolated Python processes communicating with Parley via gRPC.

**Capabilities:**
- Show notifications and dialogs
- Create custom HTML/JavaScript panels
- Read dialog data in real-time
- Subscribe to change events
- Query theme and speaker colors
- Read/write files in sandboxed storage

**Security:**
- Process isolation (crashes shouldn't affect Parley)
- Permission-based API access
- Rate limiting (1000 calls/minute)
- File sandbox per plugin

> **Warning:** Plugins run with user-level Python permissions. The security model restricts Parley API access, not Python itself. Only install plugins from trusted sources.

---

## Prerequisites

- Python 3.10+ (3.12 recommended)
- Parley 0.1.33-alpha or newer
- `pip install grpcio protobuf`

The SDK (`parley_plugin`) is bundled with Parley - no separate install needed.

---

## Quick Start

### 1. Create Plugin Directory

```
~/Parley/Plugins/Community/my-plugin/
```

### 2. Create Manifest (`plugin.json`)

```json
{
  "manifestVersion": "1.0",
  "plugin": {
    "id": "com.example.myplugin",
    "name": "My Plugin",
    "version": "1.0.0",
    "author": "Your Name",
    "description": "Does something useful",
    "parleyVersion": ">=0.1.33"
  },
  "permissions": ["ui.show_notification"],
  "entry_point": "main.py",
  "trust_level": "unverified"
}
```

### 3. Create Entry Point (`main.py`)

```python
from parley_plugin import ParleyClient

print("My Plugin starting...")

try:
    with ParleyClient() as client:
        client.show_notification("My Plugin", "Hello!")
        
        dialog_id, dialog_name = client.get_current_dialog()
        if dialog_id:
            print(f"Current dialog: {dialog_name}")

except Exception as e:
    print(f"Error: {e}")

print("My Plugin exiting...")
```

### 4. Enable and Test

1. Settings → Plugins → Enable your plugin
2. Restart Parley
3. Check logs for output

---

## Plugin Structure

```
my-plugin/
├── plugin.json          # Required: Manifest
├── main.py              # Required: Entry point
├── requirements.txt     # Optional: Dependencies
└── README.md            # Recommended
```

---

## Manifest Reference

| Field | Required | Description |
|-------|----------|-------------|
| `manifestVersion` | Yes | Always "1.0" |
| `plugin.id` | Yes | Unique ID (reverse domain) |
| `plugin.name` | Yes | Display name |
| `plugin.version` | Yes | Semantic version |
| `plugin.author` | Yes | Author name |
| `plugin.description` | Yes | Brief description |
| `plugin.parleyVersion` | Yes | Version requirement |
| `permissions` | No | Required API permissions |
| `entry_point` | Yes | Python file to run |
| `trust_level` | Yes | `official`, `verified`, or `unverified` |

### Version Requirements

- `>=0.1.5` - Version 0.1.5 or higher
- `^0.1.0` - Compatible with 0.1.x
- `~0.1.5` - Compatible with 0.1.5+ patches

---

## Permissions

Declare in manifest. Users see these before enabling.

### UI Permissions

| Permission | Description |
|------------|-------------|
| `ui.show_notification` | Toast notifications |
| `ui.show_dialog` | Modal dialogs |
| `ui.create_panel` | Custom HTML panels |
| `ui.*` | All UI permissions |

### Dialog Permissions

| Permission | Description |
|------------|-------------|
| `dialog.read` | Read dialog data |
| `dialog.subscribe_changes` | Change notifications |
| `dialog.*` | All dialog permissions |

### File Permissions

| Permission | Description |
|------------|-------------|
| `file.read` | Read from sandbox |
| `file.write` | Write to sandbox |
| `file.*` | All file permissions |

Files sandboxed to: `~/Parley/PluginData/<plugin-id>/`

### Audio Permissions

| Permission | Description |
|------------|-------------|
| `audio.play` | Play audio files |
| `audio.stop` | Stop playback |
| `audio.*` | All audio permissions |

---

## Panel Plugins

For persistent UI (like Flowchart View):

```python
from parley_plugin import ParleyClient
import time

with ParleyClient() as client:
    # Create panel window
    client.register_panel(
        panel_id="my-panel",
        title="My Panel",
        width=600,
        height=400,
        html_content="<html><body><h1>Hello!</h1></body></html>"
    )
    
    # Keep running to update content
    while True:
        dialog_id, name = client.get_current_dialog()
        if dialog_id:
            html = f"<html><body><h1>{name}</h1></body></html>"
            client.update_panel_content("my-panel", html)
        time.sleep(1)
```

**Panel APIs:**
- `register_panel(panel_id, title, width, height, html_content)`
- `update_panel_content(panel_id, html_content)`
- `get_dialog_structure()` - Full dialog tree
- `get_speaker_colors()` - Theme-aware colors

---

## Best Practices

### Error Handling

```python
from parley_plugin import (
    ParleyClient, 
    PermissionDeniedException, 
    RateLimitExceededException
)

try:
    client.show_notification("Title", "Message")
except PermissionDeniedException:
    print("Missing permission")
except RateLimitExceededException:
    print("Too many requests")
```

### Minimize API Calls

```python
# Bad: 100 notifications
for i in range(100):
    client.show_notification("Update", f"Step {i}")

# Good: Single notification
client.show_notification("Complete", "100 steps done")
```

### Logging

```python
# All print() output goes to Parley's plugin log
print("Plugin started")
print(f"Dialog: {dialog_name}")
```

---

## Troubleshooting

### Plugin Not Appearing

- Verify `plugin.json` is valid JSON
- Check `plugin.id` is unique
- Ensure `parleyVersion` matches
- Click "Refresh Plugin List" in Settings

### Permission Denied

Add required permission to manifest:
```json
"permissions": ["ui.show_notification", "dialog.read"]
```

### Rate Limit Exceeded

- Reduce API call frequency
- Batch operations when possible
- Limit: 1000 calls/minute per operation

### Plugin Crashes

- Check logs: `~/Parley/Logs/Session_*/Plugin_*.log`
- Verify dependencies installed
- Test with `python main.py` standalone
- Auto-disabled after 3 crashes

---

## Distribution

### Package Structure

```
your-plugin/
├── plugin.json
├── main.py
├── README.md
├── LICENSE
└── requirements.txt
```

### Installation Instructions

```
1. Download plugin ZIP
2. Extract to ~/Parley/Plugins/Community/<name>/
3. Settings → Plugins → Refresh
4. Enable plugin
5. Restart Parley
```

---

## Reference Implementation

See `Plugins/Official/flowchart-view/` in the Parley source for a complete example.

---

## See Also

- [Using Plugins](Using-Plugins) - User installation guide
- [Flowchart View](Flowchart-View) - Example plugin
- [GitHub Issues](https://github.com/LordOfMyatar/Radoub/issues) - Support

---

[Home](Home) | [Index](Index)
