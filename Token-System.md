# NWN Token System Guide

This guide covers using NWN dialog and journal tokens in Radoub tools, including standard tokens, highlight tokens, and custom color tokens.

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

Neverwinter Nights dialog text supports three types of tokens:

| Type | Example | Purpose |
|------|---------|---------|
| Standard | `<FirstName>` | Player character info (name, gender, class) |
| Highlight | `<StartAction>[waves]</Start>` | Visual emphasis (actions, checks) |
| Custom Color | `<CUSTOM1001>red text<CUSTOM1000>` | Colored text via SetCustomToken |

## Token Types

### Standard Tokens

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

### Highlight Tokens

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

### Custom Color Tokens

Use `SetCustomToken()` in your module's OnModuleLoad script, then reference with `<CUSTOM####>`.

**Example in dialog:**
```
<CUSTOM1001>This text is red<CUSTOM1000> and this is normal.
```

Where:
- `<CUSTOM1001>` = Open red color (set via `SetCustomToken(1001, "<cþ  >")`)
- `<CUSTOM1000>` = Close/reset color (set via `SetCustomToken(1000, "</c>")`)

## Using the Token Selector

**Keyboard Shortcut:** `Ctrl+T`

Or: Edit menu > Insert Token

The Token Selector has four tabs:

### Standard Tab
- Lists all built-in NWN tokens
- Shows example preview of selected token
- Double-click or click OK to insert

### Highlight Tab
- Choose type: Action, Check, or Highlight
- Enter text content (without brackets - they're added automatically)
- Preview shows formatted output

### Custom Colors Tab
- Lists colors from your `token-colors.json` configuration
- Shows color preview
- Inserts open + close tokens with placeholder text

### Custom Tokens Tab
- Lists user-defined non-color tokens from `custom-tokens.json`
- Supports standalone tokens (single tag insert) and paired tokens (open/close wrapping)
- See [Custom Token Configuration](#custom-token-configuration) below

**Auto-Spacing:** When inserting a token, Radoub tools automatically add a space before the token if the cursor follows a non-whitespace character. No space is added after.

## Custom Color Configuration

Custom colors are configured in `~/Radoub/token-colors.json`.

On first use of the Token Selector, Radoub creates a default configuration. Edit this file to match your module's `SetCustomToken()` values.

**Default Configuration:**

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
- `closeToken`: The token that ends colored text
- `colors`: Array of color definitions
  - `name`: Display name in Token Selector
  - `token`: The `<CUSTOM####>` to insert
  - `hexColor`: Preview color in Radoub (approximate the NWN color)

## Custom Token Configuration

Custom (non-color) tokens are configured in `~/Radoub/custom-tokens.json`. These are separate from color tokens and appear in the **Custom Tokens** tab of the Token Selector.

An empty file is created on first use. Add your module's custom tokens to this file.

### Token Types

**Standalone**: Inserts a single tag (e.g., a custom variable reference).

**Paired**: Wraps selected text with open/close tags.

### Example Configuration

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
| `name` | Yes | Display name in Token Selector (must be unique) |
| `type` | Yes | `"standalone"` or `"paired"` |
| `tag` | Standalone only | The `<CUSTOM####>` tag to insert |
| `openTag` | Paired only | Opening tag |
| `closeTag` | Paired only | Closing tag |

All tags must match the `<CUSTOM####>` format. Invalid or duplicate entries are skipped with a warning in the log.

---

## Module Setup (NWScript)

To use custom colors in your module, add `SetCustomToken()` calls to your OnModuleLoad script.

**NWN Color Format:** `<c###>` where each `#` is an ASCII character (32-255) representing RGB values.

**Example OnModuleLoad Script:**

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

**Note:** The actual color values use ASCII characters. `þ` is ASCII 254, `\x80` is ASCII 128 (hex), ` ` (space) is ASCII 32. Adjust these values to match your desired colors.

## Important Notes for Existing Modules

**If your module already uses color tokens:**

Your existing `SetCustomToken()` numbers may differ from Radoub's defaults. You have two options:

**Option 1: Update token-colors.json (Recommended)**

Edit `~/Radoub/token-colors.json` to match your module's existing token numbers.

Example: If your module uses CUSTOM500 for red:
```json
{ "name": "Red", "token": "<CUSTOM500>", "hexColor": "#FF0000" }
```

**Option 2: Update Module Scripts**

Change your module's `SetCustomToken()` calls to match Radoub's default numbering (1000-1019).

**Important:** If you choose this option, you must also update all existing dialog files that reference the old token numbers. The token text (e.g., `<CUSTOM500>`) is stored literally in dialog files, so any conversations using old token numbers will need to be edited to use the new numbers.

**Why This Matters:**

- Tokens inserted by Radoub tools use the numbers from `token-colors.json`
- If these don't match your module's `SetCustomToken()` calls, the game displays "invalid token" instead of colored text
- The dialog file stores the literal token text (`<CUSTOM1001>`), not the resolved color

---

*Page freshness: 2026-04-12*
