# Installation & Uninstallation — AgencyOS Lite

## Requirements
- Claude Code CLI with an active supported Claude subscription.
- Windows, macOS, or Linux. Zero `npm install` and zero external paid APIs required.

## Launch
```bash
claude --plugin-dir "/path/to/agencyos-lite"
```

## Optional Terminal Shortcut
- **Windows PowerShell (`$PROFILE`):** `function agencyos-lite { claude --plugin-dir "C:\Tools\agencyos-lite" @args }`
- **macOS / Linux (`~/.zshrc` or `~/.bashrc`):** `alias agencyos-lite='claude --plugin-dir "$HOME/Tools/agencyos-lite"'`

## Uninstall
Remove any optional shell alias and delete the `agencyos-lite` folder. Your local `.agencyos-lite/` project outputs are never deleted automatically.
