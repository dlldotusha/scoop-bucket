# codexer for Scoop

This bucket installs the Windows build of [codexer](https://github.com/dlldotusha/codexer). It selects the AMD64, ARM64 or x86 executable and verifies its SHA-256 checksum. Install a compatible Codex CLI separately.

## Install

In PowerShell with [Scoop](https://scoop.sh/) installed, run

```powershell
scoop bucket add dlldotusha https://github.com/dlldotusha/scoop-bucket
scoop install dlldotusha/codexer
codexer --version
```

Sign in with `codexer login` and open the panel with `codexer`.

## Remove

```powershell
scoop uninstall codexer
scoop bucket rm dlldotusha
```

[Downloads and release notes](https://github.com/dlldotusha/codexer/releases) / [GNU AGPLv3](https://github.com/dlldotusha/codexer/blob/main/LICENSE)
