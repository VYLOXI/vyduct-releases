# Vyduct — releases

Published binaries for **Vyduct**, a self-hosted tunnel agent.
This repository holds build artifacts only; the source lives in a separate repository.

## Install

**Windows (PowerShell):**

```powershell
irm https://github.com/VYLOXI/vyduct-releases/releases/latest/download/install.ps1 | iex
```

Installs `vyduct.exe` into `%LOCALAPPDATA%\Programs\vyduct` and adds it to your PATH.
No administrator rights, no Python — the binary carries its own runtime.

Or download `vyduct-windows-x64.exe` from the [latest release](https://github.com/VYLOXI/vyduct-releases/releases/latest),
rename it to `vyduct.exe`, and put it anywhere on your PATH.

## Use

```bash
vyduct config set edge-host your-edge.example.com
vyduct config set tls true
vyduct config set auth-token YOUR_TOKEN

vyduct http 3000
#  ->  https://myapp.your-edge.example.com
```

A request inspector runs alongside each tunnel at <http://127.0.0.1:4040>.

## Verifying a download

Every release ships `SHA256SUMS.txt`:

```powershell
Get-FileHash vyduct-windows-x64.exe -Algorithm SHA256
```

The binaries are unsigned, so Windows SmartScreen warns on first run.
Check the hash before choosing *More info → Run anyway*.

## Platforms

Windows x64 today. PyInstaller cannot cross-compile, so Linux and macOS
builds must be produced on those platforms.

---

MIT licensed. Built by [VYLOXI](https://github.com/VYLOXI).
