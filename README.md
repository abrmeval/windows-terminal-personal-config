# Windows Terminal Personal Configuration

This repository stores a personal configuration for Windows Terminal.

The repository's [`settings.json`](settings.json) is the original, source-controlled copy of the Windows Terminal configuration. Windows Terminal's normal settings file is linked to this repository file by a symbolic link, so changes made in this repository are reflected in Windows Terminal:

```text
%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json
    -> WORKSPACE\windows-terminal-personal-config\settings.json
```

If Windows Terminal is installed from another distribution or channel, it may use a different package name, for example `Microsoft.WindowsTerminalPreview_8wekyb3d8bbwe`.

The configuration defines:

- the default and available terminal profiles
- the default appearance and Agave Nerd Font
- a custom teal color scheme
- pane-split actions and keybindings
- the new-tab menu

## Symbolic link setup

Create the link using an elevated Command Prompt or PowerShell after backing up any existing settings file. Execute the script CreateSymbolicLink.ps1 and follow the instructions.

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
