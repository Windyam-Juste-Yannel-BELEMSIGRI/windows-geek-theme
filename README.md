# windows-geek-theme

Dark Windows 11 setup for data engineering and SOC work: tiling (GlazeWM), top bar (Zebar), Windows Terminal, PowerShell, VS Code and WSL Debian with the same theme.

![generated wallpaper](docs/wallpaper-preview.png)

- One script, `install.ps1`, runs numbered steps from `steps/`. Each one is idempotent.
- Every registry value and file it changes is logged. `revert.ps1` undoes all of it.
- Step 00 creates a restore point. If that fails, nothing else runs.
- winget only. No code injected into `explorer.exe` or DWM. Defender, UAC and firewall are never touched.

## Install

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -DryRun   # show the plan
powershell -ExecutionPolicy Bypass -File .\install.ps1           # apply (asks before installs, WSL and HKLM)
.\install.ps1 -Steps 1,2,8                                       # selected steps only
powershell -ExecutionPolicy Bypass -File .\revert.ps1            # undo everything
```

Requires Windows 11 (tested on Pro, build 26200), PowerShell 5.1+ and winget.

Full guide (in French): [docs/GUIDE.md](docs/GUIDE.md).

MIT license.
