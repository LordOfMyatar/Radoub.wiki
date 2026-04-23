# Installing Additional Language Dictionaries

Parley bundles English (US) spell-checking by default. You can install additional languages from LibreOffice's open-source dictionaries.

## Table of Contents

- [Quick Start](#quick-start)
- [Supported Languages](#supported-languages)
- [Download Commands](#download-commands)
- [Step-by-Step Installation](#step-by-step-installation)
- [Custom Word Dictionaries](#custom-word-dictionaries)
- [Troubleshooting](#troubleshooting)

## Quick Start

1. Run the PowerShell/curl commands below for your language
2. Restart Parley or click Refresh in Settings → Dictionaries
3. Select your language from the Primary Language dropdown

## Supported Languages

| Language | Code | GitHub Folder |
|----------|------|---------------|
| English (US) | en_US | Bundled |
| English (UK) | en_GB | [en](https://github.com/LibreOffice/dictionaries/tree/master/en) |
| Spanish (Spain) | es_ES | [es](https://github.com/LibreOffice/dictionaries/tree/master/es) |
| Spanish (Mexico) | es_MX | [es](https://github.com/LibreOffice/dictionaries/tree/master/es) |
| French | fr_FR | [fr_FR](https://github.com/LibreOffice/dictionaries/tree/master/fr_FR) |
| German | de_DE | [de](https://github.com/LibreOffice/dictionaries/tree/master/de) |
| Italian | it_IT | [it_IT](https://github.com/LibreOffice/dictionaries/tree/master/it_IT) |
| Portuguese (Brazil) | pt_BR | [pt_BR](https://github.com/LibreOffice/dictionaries/tree/master/pt_BR) |
| Portuguese (Portugal) | pt_PT | [pt_PT](https://github.com/LibreOffice/dictionaries/tree/master/pt_PT) |
| Dutch | nl_NL | [nl_NL](https://github.com/LibreOffice/dictionaries/tree/master/nl_NL) |
| Polish | pl_PL | [pl_PL](https://github.com/LibreOffice/dictionaries/tree/master/pl_PL) |
| Russian | ru_RU | [ru_RU](https://github.com/LibreOffice/dictionaries/tree/master/ru_RU) |

Browse all languages: https://github.com/LibreOffice/dictionaries

## Download Commands

Copy and paste these commands to install dictionaries. Commands create the folder and download both required files.

<details>
<summary><strong>Windows (PowerShell)</strong></summary>

**French (fr_FR)**
```powershell
$dict = "$env:USERPROFILE\Radoub\Dictionaries\fr_FR"
New-Item -ItemType Directory -Path $dict -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/fr_FR/fr.dic" -OutFile "$dict\fr_FR.dic"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/fr_FR/fr.aff" -OutFile "$dict\fr_FR.aff"
```

**Spanish (es_ES)**
```powershell
$dict = "$env:USERPROFILE\Radoub\Dictionaries\es_ES"
New-Item -ItemType Directory -Path $dict -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/es/es_ES.dic" -OutFile "$dict\es_ES.dic"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/es/es_ES.aff" -OutFile "$dict\es_ES.aff"
```

**German (de_DE)**
```powershell
$dict = "$env:USERPROFILE\Radoub\Dictionaries\de_DE"
New-Item -ItemType Directory -Path $dict -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/de/de_DE_frami.dic" -OutFile "$dict\de_DE.dic"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/de/de_DE_frami.aff" -OutFile "$dict\de_DE.aff"
```

**Italian (it_IT)**
```powershell
$dict = "$env:USERPROFILE\Radoub\Dictionaries\it_IT"
New-Item -ItemType Directory -Path $dict -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/it_IT/it_IT.dic" -OutFile "$dict\it_IT.dic"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/it_IT/it_IT.aff" -OutFile "$dict\it_IT.aff"
```

**Portuguese - Brazil (pt_BR)**
```powershell
$dict = "$env:USERPROFILE\Radoub\Dictionaries\pt_BR"
New-Item -ItemType Directory -Path $dict -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/pt_BR/pt_BR.dic" -OutFile "$dict\pt_BR.dic"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/pt_BR/pt_BR.aff" -OutFile "$dict\pt_BR.aff"
```

**English - UK (en_GB)**
```powershell
$dict = "$env:USERPROFILE\Radoub\Dictionaries\en_GB"
New-Item -ItemType Directory -Path $dict -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_GB.dic" -OutFile "$dict\en_GB.dic"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_GB.aff" -OutFile "$dict\en_GB.aff"
```

</details>

<details>
<summary><strong>macOS / Linux (curl)</strong></summary>

**French (fr_FR)**
```bash
mkdir -p ~/Radoub/Dictionaries/fr_FR
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/fr_FR/fr.dic" -o ~/Radoub/Dictionaries/fr_FR/fr_FR.dic
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/fr_FR/fr.aff" -o ~/Radoub/Dictionaries/fr_FR/fr_FR.aff
```

**Spanish (es_ES)**
```bash
mkdir -p ~/Radoub/Dictionaries/es_ES
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/es/es_ES.dic" -o ~/Radoub/Dictionaries/es_ES/es_ES.dic
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/es/es_ES.aff" -o ~/Radoub/Dictionaries/es_ES/es_ES.aff
```

**German (de_DE)**
```bash
mkdir -p ~/Radoub/Dictionaries/de_DE
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/de/de_DE_frami.dic" -o ~/Radoub/Dictionaries/de_DE/de_DE.dic
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/de/de_DE_frami.aff" -o ~/Radoub/Dictionaries/de_DE/de_DE.aff
```

**Italian (it_IT)**
```bash
mkdir -p ~/Radoub/Dictionaries/it_IT
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/it_IT/it_IT.dic" -o ~/Radoub/Dictionaries/it_IT/it_IT.dic
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/it_IT/it_IT.aff" -o ~/Radoub/Dictionaries/it_IT/it_IT.aff
```

**Portuguese - Brazil (pt_BR)**
```bash
mkdir -p ~/Radoub/Dictionaries/pt_BR
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/pt_BR/pt_BR.dic" -o ~/Radoub/Dictionaries/pt_BR/pt_BR.dic
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/pt_BR/pt_BR.aff" -o ~/Radoub/Dictionaries/pt_BR/pt_BR.aff
```

**English - UK (en_GB)**
```bash
mkdir -p ~/Radoub/Dictionaries/en_GB
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_GB.dic" -o ~/Radoub/Dictionaries/en_GB/en_GB.dic
curl -sL "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_GB.aff" -o ~/Radoub/Dictionaries/en_GB/en_GB.aff
```

</details>

## Step-by-Step Installation

### Manual Download (Browser)

If you prefer to download manually:

1. Go to the GitHub folder for your language (links in table above)
2. Click on the `.dic` file, then click "Raw" button, then right-click → Save As
3. Click on the `.aff` file, then click "Raw" button, then right-click → Save As
4. Create folder: `~/Radoub/Dictionaries/{lang_code}/`
5. Move both files into the folder, renaming to match the folder name

### File Naming Requirements

The folder name and file names must match exactly:

```
~/Radoub/Dictionaries/{code}/{code}.dic
~/Radoub/Dictionaries/{code}/{code}.aff
```

Examples:
- `es_ES/es_ES.dic` + `es_ES/es_ES.aff`
- `fr_FR/fr_FR.dic` + `fr_FR/fr_FR.aff`
- `spanish/es_ES.dic` (folder name doesn't match)
- `es_ES/spanish.dic` (file name doesn't match)

### Source File Names

Some LibreOffice dictionaries have different source names. The download commands above handle this automatically:

| Language | Source Files | Rename To |
|----------|-------------|-----------|
| French | fr.dic, fr.aff | fr_FR.dic, fr_FR.aff |
| German | de_DE_frami.dic, de_DE_frami.aff | de_DE.dic, de_DE.aff |
| Others | Usually match the code | No rename needed |

## Custom Word Dictionaries

You can also add custom word lists (JSON format) for domain-specific terminology:

1. Create a JSON file in `~/Radoub/Dictionaries/`:
   ```json
   {
     "version": "1.0",
     "source": "My Custom Terms",
     "description": "Project-specific terminology",
     "words": ["Customword1", "Customword2"]
   }
   ```

2. Save as `myterms.dic` or `myterms.json`

3. Enable in Settings → Dictionaries → Custom Dictionaries

## Troubleshooting

### Language doesn't appear in dropdown

- Verify both `.dic` and `.aff` files exist
- Check folder name matches language code exactly
- Click "Refresh" in Settings → Dictionaries
- Check file permissions

### "Open Dictionaries Folder" button

Use this button in Settings to quickly navigate to the correct location.

### Dictionary not working

- Ensure files are not corrupted (re-download)
- Some languages have multiple variants (es_ES vs es_MX)
- Check Parley logs for error messages

### Finding the dictionaries folder

Click "Open Dictionaries Folder" in Settings → Dictionaries, or navigate to:

- **Windows**: `C:\Users\{YourName}\Radoub\Dictionaries\`
- **macOS**: `/Users/{YourName}/Radoub\Dictionaries/`
- **Linux**: `/home/{YourName}/Radoub/Dictionaries/`

## License

LibreOffice dictionaries are available under various open-source licenses (typically LGPL, GPL, or MPL). Check individual dictionary folders for specific license terms.

---

*Page freshness: 2026-04-22*
