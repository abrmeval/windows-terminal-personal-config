# Windows Terminal Personal Configuration

This repository stores a personal configuration for Windows Terminal.

The complete configuration is in [`settings.json`](settings.json). It defines:

- the default and available terminal profiles
- the default appearance and Agave Nerd Font
- a custom teal color scheme
- pane-split actions and keybindings
- the new-tab menu

## Install or apply the configuration

1. Back up the existing Windows Terminal settings.
2. Open Windows Terminal settings and choose **Open JSON**.
3. Copy the contents of [`settings.json`](settings.json) into the opened file.
4. Save the file and restart Windows Terminal if the changes are not applied automatically.

The in-app JSON editor is the safest way to identify the exact per-user settings path on your installation.

## Configuration summary

### Appearance

Windows PowerShell is the default profile. The `profiles.defaults` section applies:

- teal solarized color scheme
- Agave Nerd Font
- 86% opacity
- acrylic disabled

The named `Teal Solarized PowerShell-AMV` scheme provides the terminal palette and cursor and selection colors.

### Profiles

The profile list includes Windows PowerShell, Command Prompt, Azure Cloud Shell, Visual Studio developer shells, WSL Ubuntu, and PowerShell Core.

Visual Studio, Azure, and WSL entries use their packaged `source` values and may only appear when those integrations are installed.

### Actions and keybindings

The custom actions add vertical and horizontal pane splits:

| Shortcut | Action |
| --- | --- |
| `Ctrl+Shift+D` | Split pane vertically |
| `Ctrl+Shift+E` | Split pane horizontally |
| `Alt+Shift+D` | Duplicate pane |
| `Ctrl+Shift+X` | Close pane |
| `Ctrl+C` | Copy |
| `Ctrl+V` | Paste |
| `Ctrl+Shift+F` | Find |

## Validate changes

There is no build, test, lint, or package setup in this repository. From PowerShell, validate the JSON syntax with:

```powershell
Get-Content .\settings.json -Raw | ConvertFrom-Json
```

After validating, open the file in Windows Terminal settings and confirm that Terminal accepts it. Windows Terminal can report schema or profile errors that a generic JSON parser will not detect.
