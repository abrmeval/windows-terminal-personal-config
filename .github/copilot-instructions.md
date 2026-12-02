# Copilot instructions

## Repository purpose

This repository is a source-controlled Windows Terminal personal configuration. It contains one configuration artifact, `settings.json`; it is not an application and has no build or runtime source tree.

## Working with `settings.json`

- Preserve both `$help` and `$schema`; the latter points Windows Terminal at the settings JSON schema.
- Use the existing 2-space JSON indentation and keep property names and Windows Terminal enum/action values intact.
- Make appearance changes in `profiles.defaults` for values shared by every profile.
- Make profile-specific changes in the matching object in `profiles.list`; profile objects override inherited defaults.
- Keep stable profile GUIDs and custom action IDs. IDs in `keybindings` must reference an existing action `id`, a built-in Terminal command ID, or remain a valid built-in ID when using shorthand.
- Preserve Windows-style environment variables and escaped backslashes in `commandline` values, such as `%SystemRoot%\\System32\\...`.
- Keep `schemes[].name` in sync with `profiles.defaults.colorScheme`.
- Review the Visual Studio, Azure, WSL, and PowerShell Core profile entries as optional platform integrations; their `source` fields should not be converted to a `commandline` without a deliberate profile change.
- The custom split-pane actions use `User.SplitVertical` and `User.SplitHorizontal`; keep their action IDs and keybindings paired.

## Validation

No build, test, or lint commands are configured.

Check JSON syntax locally with:

```powershell
Get-Content .\settings.json -Raw | ConvertFrom-Json
```

For a broader configuration check, open `settings.json` through Windows Terminal's **Open JSON** settings action and save/reload it so Windows Terminal validates profile GUIDs, actions, keybindings, sources, and schema-supported properties.
