# NWN token system guide

Use NWN dialog and journal tokens in Radoub tools — standard, highlight, and custom color tokens.

**Applies to:** Parley, Manifest, Quartermaster, Relique

## Table of Contents

- [Overview](#overview)
- [Token Types](#token-types)
- [Using the Token Selector](#using-the-token-selector)
- [Custom Color Configuration](#custom-color-configuration)
- [Custom Token Configuration](#custom-token-configuration)
- [Module Setup (NWScript)](#module-setup-nwscript)
- [Important Notes for Existing Modules](#important-notes-for-existing-modules)

## Overview

Neverwinter Nights dialog text supports three token types:

| Type | Example | Purpose |
|------|---------|---------|
| Standard | `<FirstName>` | Player character info (name, gender, class) |
| Highlight | `<StartAction>[waves]</Start>` | Visual emphasis (actions, checks) |
| Custom Color | `<CUSTOM1001>red text<CUSTOM1000>` | Colored text via `SetCustomToken` |

## Token types

### Standard tokens

Built into the Aurora Engine. No module setup required.

**Name Tokens:**
- `<FirstName>` - Character's first name
- `<LastName>` - Character's last name
- `<FullName>` - Full character name
- `<PlayerName>` - Player's login name

**Gender Tokens (capitalized for sentence start):**
- `<He/She>`, `<Him/Her>`, `<His/Her>`, `<His/Hers>`
- `<Boy/Girl>`, `<Lad/Lass>`, `<Man/Woman>`
- `<Lord/Lady>`, `<Sir/Madam>`, `<Master/Mistress>`
- `<Brother/Sister>`, `<Male/Female>`, `<Mister/Missus>`

**Gender Tokens (lowercase for mid-sentence):**
- `<he/she>`, `<him/her>`, `<his/her>`, `<his/hers>`
- `<boy/girl>`, `<lad/lass>`, `<man/woman>`
- `<lord/lady>`, `<sir/madam>`, `<master/mistress>`
- `<brother/sister>`, `<male/female>`, `<mister/missus>`

**Other:**
- `<bitch/bastard>` - Gender-specific insult

**Character Info:**
- `<Class>` / `<class>` - Character's primary class
- `<Race>` / `<race>` - Character's race
- `<Subrace>` - Character's subrace
- `<Deity>` - Character's deity
- `<Level>` - Character's total level
- `<Alignment>` / `<alignment>` - Full alignment (e.g., "Chaotic Good")
- `<Good/Evil>` / `<good/evil>` - Alignment on good/evil axis
- `<Lawful/Chaotic>` / `<lawful/chaotic>` - Alignment on law/chaos axis
- `<Law/Chaos>` / `<law/chaos>` - Same as above

**Time Tokens:**
- `<Day/Night>` / `<day/night>` - Current time of day
- `<GameMonth>` - Current month name
- `<GameTime>` - Time period (Morning, Afternoon, Evening, Night)
- `<GameYear>` - Current year
- `<QuarterDay>` / `<quarterday>` - Time period

### Highlight tokens

Visual emphasis for dialog text. Rendered in color in-game.

| Token | Color | Use For |
|-------|-------|---------|
| `<StartAction>...<End>` | Green | Character actions: `[Character waves]` |
| `<StartCheck>...<End>` | Red | Skill checks: `[Persuade]` |
| `<StartHighlight>...<End>` | Blue | Important info: `[Quest item]` |

**Example:**
```
<StartAction>[The merchant leans closer]</Start> "I have what you seek."
```

### Custom color tokens

Use `SetCustomToken()` in your module's OnModuleLoad script, then reference it with `<CUSTOM####>`.

**Example in dialog:**
```
<CUSTOM1001>This text is red<CUSTOM1000> and this is normal.
```

Where:
- `<CUSTOM1001>` = Open red color (set via `SetCustomToken(1001, "<cþ  >")`)
- `<CUSTOM1000>` = Close/reset color (set via `SetCustomToken(1000, "</c>")`)

## Using the Token Selector

Press `Ctrl+T` or use **Edit > Insert Token**.

The Token Selector has four tabs:

### Standard tab

- Lists every built-in NWN token
- Shows an example preview of the selected token
- Double-click or click OK to insert

### Highlight tab

- Pick a type: Action, Check, or Highlight
- Enter the text content (brackets are added automatically)
- Preview shows the formatted output

### Custom Colors tab

- Lists colors from `token-colors.json`
- Shows a color preview
- Inserts open and close tokens around placeholder text

### Custom Tokens tab

- Lists user-defined non-color tokens from `custom-tokens.json`
- Supports standalone tokens (single tag insert) and paired tokens (open/close wrapping)
- See [Custom token configuration](#custom-token-configuration)

**Auto-spacing:** Radoub tools add a space before a token when the cursor follows a non-whitespace character. No space is added after.

## Custom color configuration

Custom colors live in `~/Radoub/token-colors.json`.

On first use of the Token Selector, Radoub creates a default configuration. Edit the file to match your module's `SetCustomToken()` values.

**Default configuration:**

The file uses JSON Unicode escaping (`\u003C` for `<`, `\u003E` for `>`):

```json
{
  "description": "User-defined color tokens for NWN dialog/journal text...",
  "closeToken": "\u003CCUSTOM1000\u003E",
  "colors": [
    { "name": "Red", "token": "\u003CCUSTOM1001\u003E", "hexColor": "#FE2020" },
    { "name": "Green", "token": "\u003CCUSTOM1002\u003E", "hexColor": "#20FE20" },
    { "name": "Blue", "token": "\u003CCUSTOM1003\u003E", "hexColor": "#2020FE" },
    { "name": "Cyan", "token": "\u003CCUSTOM1004\u003E", "hexColor": "#20FEFE" },
    { "name": "Magenta", "token": "\u003CCUSTOM1005\u003E", "hexColor": "#FE20FE" },
    { "name": "Yellow", "token": "\u003CCUSTOM1006\u003E", "hexColor": "#FEFE20" },
    { "name": "Black", "token": "\u003CCUSTOM1007\u003E", "hexColor": "#202020" },
    { "name": "Dark Red", "token": "\u003CCUSTOM1008\u003E", "hexColor": "#A52020" },
    { "name": "Dark Green", "token": "\u003CCUSTOM1009\u003E", "hexColor": "#20A520" },
    { "name": "Dark Blue", "token": "\u003CCUSTOM1010\u003E", "hexColor": "#2020A5" },
    { "name": "Dark Cyan", "token": "\u003CCUSTOM1011\u003E", "hexColor": "#20A5A5" },
    { "name": "Dark Magenta", "token": "\u003CCUSTOM1012\u003E", "hexColor": "#A520A5" },
    { "name": "Dark Yellow", "token": "\u003CCUSTOM1013\u003E", "hexColor": "#A5A520" },
    { "name": "Grey", "token": "\u003CCUSTOM1014\u003E", "hexColor": "#A5A5A5" },
    { "name": "Orange", "token": "\u003CCUSTOM1015\u003E", "hexColor": "#FEA520" },
    { "name": "Dark Orange", "token": "\u003CCUSTOM1016\u003E", "hexColor": "#FE8C20" },
    { "name": "Brown", "token": "\u003CCUSTOM1017\u003E", "hexColor": "#DAA523" },
    { "name": "Dark Brown", "token": "\u003CCUSTOM1018\u003E", "hexColor": "#C28620" },
    { "name": "Dark Grey", "token": "\u003CCUSTOM1019\u003E", "hexColor": "#8C8C8C" }
  ]
}
```

**Note:** When editing manually, you can use either `<CUSTOM1001>` or `\u003CCUSTOM1001\u003E` - both are valid JSON.

**Customizing:**

- `closeToken` — token that ends colored text
- `colors` — array of color definitions
  - `name` — display name in the Token Selector
  - `token` — the `<CUSTOM####>` to insert
  - `hexColor` — preview color in Radoub (approximate the NWN color)

## Custom token configuration

Non-color custom tokens live in `~/Radoub/custom-tokens.json`. They appear in the **Custom Tokens** tab of the Token Selector.

Radoub creates an empty file on first use. Add your module's custom tokens to it.

### Token types

**Standalone** — inserts a single tag (e.g., a custom variable reference).

**Paired** — wraps selected text with open and close tags.

### Example configuration

```json
{
  "tokens": [
    {
      "name": "Quest Giver Name",
      "type": "standalone",
      "tag": "<CUSTOM500>"
    },
    {
      "name": "Italic Text",
      "type": "paired",
      "openTag": "<CUSTOM2001>",
      "closeTag": "<CUSTOM2000>"
    }
  ]
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Display name in the Token Selector (must be unique) |
| `type` | Yes | `"standalone"` or `"paired"` |
| `tag` | Standalone only | The `<CUSTOM####>` tag to insert |
| `openTag` | Paired only | Opening tag |
| `closeTag` | Paired only | Closing tag |

Tags must match the `<CUSTOM####>` format. Invalid or duplicate entries are skipped with a warning in the log.

---

## Module setup (NWScript)

To use custom colors, add `SetCustomToken()` calls to your module's OnModuleLoad script.

**NWN color format:** `<c###>` where each `#` is an ASCII character (32–255) representing an RGB component.

**Example OnModuleLoad script:**

```c
// Color token setup - add to your OnModuleLoad script
void SetupColorTokens()
{
    // Close token (required)
    SetCustomToken(1000, "</c>");

    // Basic colors (matching Radoub defaults)
    SetCustomToken(1001, "<cþ  >");    // Red     (254,32,32)
    SetCustomToken(1002, "<c þ >");    // Green   (32,254,32)
    SetCustomToken(1003, "<c  þ>");    // Blue    (32,32,254)
    SetCustomToken(1004, "<c þþ>");    // Cyan    (32,254,254)
    SetCustomToken(1005, "<cþ þ>");    // Magenta (254,32,254)
    SetCustomToken(1006, "<cþþ >");    // Yellow  (254,254,32)
    SetCustomToken(1007, "<c   >");    // Black   (32,32,32)

    // Dark variants
    SetCustomToken(1008, "<c\x80  >");    // Dark Red     (128,32,32)
    SetCustomToken(1009, "<c \x80 >");    // Dark Green   (32,128,32)
    SetCustomToken(1010, "<c  \x80>");    // Dark Blue    (32,32,128)
    SetCustomToken(1011, "<c \x80\x80>"); // Dark Cyan    (32,128,128)
    SetCustomToken(1012, "<c\x80 \x80>"); // Dark Magenta (128,32,128)
    SetCustomToken(1013, "<c\x80\x80 >"); // Dark Yellow  (128,128,32)
    SetCustomToken(1014, "<c\x80\x80\x80>"); // Grey      (128,128,128)

    // Additional colors
    SetCustomToken(1015, "<cþ\x80 >");    // Orange       (254,128,32)
    SetCustomToken(1016, "<c\x80@ >");    // Dark Orange  (128,64,32)
    SetCustomToken(1017, "<c\x80@ >");    // Brown        (128,64,32)
    SetCustomToken(1018, "<c@  >");       // Dark Brown   (64,32,32)
    SetCustomToken(1019, "<c@@@>");       // Dark Grey    (64,64,64)
}

void main()
{
    // ... your other OnModuleLoad code ...
    SetupColorTokens();
}
```

The color values use ASCII characters. `þ` is ASCII 254, `\x80` is ASCII 128 (hex), and a space is ASCII 32. Adjust them to match your desired colors.

## Important notes for existing modules

If your module already uses color tokens, your `SetCustomToken()` numbers may differ from Radoub's defaults. You have two options.

**Option 1: Update `token-colors.json` (recommended)**

Edit `~/Radoub/token-colors.json` to match your module's existing token numbers.

If your module uses `CUSTOM500` for red:

```json
{ "name": "Red", "token": "<CUSTOM500>", "hexColor": "#FF0000" }
```

**Option 2: Update module scripts**

Change your module's `SetCustomToken()` calls to match Radoub's default numbering (1000–1019).

If you go this route, you must also update existing dialog files that reference the old numbers. The token text (e.g., `<CUSTOM500>`) is stored literally in dialog files.

**Why this matters:**

- Tokens inserted by Radoub tools use the numbers in `token-colors.json`.
- When those don't match the module's `SetCustomToken()` calls, the game shows "invalid token" instead of colored text.
- The dialog file stores the literal token text (`<CUSTOM1001>`), not the resolved color.

---

*Page freshness: 2026-05-24*
