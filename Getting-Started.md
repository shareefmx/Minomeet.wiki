# Getting started

This page covers installing Minomeet AI, verifying release files, completing the first launch on your operating system, and walking through the first-run setup wizard.

## Table of contents

- [Installation packages (v0.1.34)](#installation-packages-v0134)
- [Quick install scripts](#quick-install-scripts)
- [Manual checksum verification](#manual-checksum-verification)
- [First launch instructions](#first-launch-instructions)
- [First-run setup wizard](#first-run-setup-wizard)
- [System requirements](#system-requirements)

## Installation packages (v0.1.34)

Installers are published on [GitHub Releases (`v0.1.34`)](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.34) and linked from [minomeet.in/download](https://www.minomeet.in/download/).

| Platform | Target architecture | Release files (`v0.1.34`) | Status |
|---|---|---|---|
| macOS Apple Silicon (macOS 11+) | `aarch64-apple-darwin` | `Minomeet_0.1.34_aarch64.dmg`, `Minomeet_0.1.34_aarch64.app.tar.gz`, `Minomeet_0.1.34_aarch64.app.tar.gz.sig` | Ad-hoc signed, not notarized |
| macOS Intel (macOS 10.13+) | `x86_64-apple-darwin` | `Minomeet_0.1.34_x64.dmg`, `Minomeet_0.1.34_x64.app.tar.gz`, `Minomeet_0.1.34_x64.app.tar.gz.sig` | Ad-hoc signed, not notarized; interactive runtime Not verified |
| Windows x64 | `x86_64-pc-windows-msvc` | `Minomeet_0.1.34_x64-setup.exe`, `Minomeet_0.1.34_x64-setup.exe.sig`, `Minomeet_0.1.34_x64_en-US.msi`, `Minomeet_0.1.34_x64_en-US.msi.sig` | Beta / runtime Not verified; unsigned (no Authenticode signature) |
| Linux x64 (DEB / AppImage) | `x86_64-unknown-linux-gnu` | `Minomeet_0.1.34_amd64.deb`, `Minomeet_0.1.34_amd64.deb.sig`, `Minomeet_0.1.34_amd64.AppImage`, `Minomeet_0.1.34_amd64.AppImage.sig` | Beta / runtime Not verified; no RPM attached |
| Windows ARM64 / Linux ARM64 | `aarch64` | None attached | Unsupported |

Release integrity attachments in `v0.1.34`:

- `SHA256SUMS.txt` (SHA-256 package checksums)
- `SHA256SUMS.txt.sigstore.json` (Cosign keyless signature bundle for checksums)
- `minomeet-v0.1.34-provenance.sigstore.json` (GitHub build provenance attestation)
- `minomeet-sbom.cdx.json` and `minomeet-sbom.spdx.json` (CycloneDX and SPDX SBOMs)
- `latest.json` (signed Tauri updater manifest)

> **Beta:** Windows x64 and Linux x86_64 release artifacts pass automated CI builds, but interactive desktop testing on physical Windows and Linux machines is marked **Not verified** in project documentation.

## Quick install scripts

Official CLI installers select a stable release, download its manifest, and verify SHA-256 checksums before installing. Inspect the script URL before running it.

### macOS

Detects Apple Silicon or Intel automatically, verifies the DMG, asks before replacing an existing installation, and never calls `sudo` or strips quarantine attributes:

```sh
(d=$(mktemp -d) && trap 'rm -rf "$d"' EXIT && curl -fsSL https://minomeet.in/install.sh -o "$d/install.sh" && bash "$d/install.sh")
```

Useful preflight flags: `--check`, `--dry-run`, `--arch aarch64`, `--arch x64`, `--version <tag>`, `--no-launch`.

### Windows (PowerShell 5.1+)

Downloads and verifies the MSI before launching the standard Windows Installer UAC prompt:

```powershell
& ([scriptblock]::Create((Invoke-WebRequest -UseBasicParsing -Uri 'https://minomeet.in/install.ps1').Content))
```

Supports `-Check` and `-DryRun -NoLaunch`.

### Linux x86_64

Installs the verified AppImage under `~/.local` without `sudo` by default, or add `--format deb` on Debian/Ubuntu (prompts before running `sudo apt-get`):

```sh
(d=$(mktemp -d) && trap 'rm -rf "$d"' EXIT && curl -fsSL https://minomeet.in/install-linux.sh -o "$d/install-linux.sh" && bash "$d/install-linux.sh")
```

Supports `--check`, `--dry-run`, and `--format deb`.

## Manual checksum verification

Download the installer and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.34) into the same folder, then verify:

```sh
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

```powershell
# Windows PowerShell
Get-FileHash .\Minomeet_0.1.34_x64-setup.exe -Algorithm SHA256
Get-FileHash .\Minomeet_0.1.34_x64_en-US.msi -Algorithm SHA256
```

## First launch instructions

### macOS Gatekeeper

Minomeet builds for macOS use ad-hoc code signing (`-`) and are **not notarized by Apple**.

1. Verify the downloaded DMG against `SHA256SUMS.txt`, open it, and drag **Minomeet** into **Applications**.
2. On first launch, if macOS displays a warning that the developer cannot be verified, click **Done**.
3. Open **System Settings -> Privacy & Security -> Security** and click **Open Anyway** next to Minomeet.

> **Warning:** If macOS reports that the app is damaged or your checksum does not match `SHA256SUMS.txt`, stop and delete the file. Re-download from GitHub Releases rather than bypassing Gatekeeper with `xattr`. Only use `xattr -cr /Applications/Minomeet.app` if you explicitly understand the local provenance and the SHA-256 checksum matches (documented in the in-app manual updater fallback).

### Windows SmartScreen

Windows `.msi` and `-setup.exe` installers do not carry an Authenticode publisher certificate. Verify the SHA-256 hash before running. Do not disable SmartScreen if Windows reports malware or file corruption; stop and open a GitHub issue.

### Linux

- **Debian or Ubuntu:** `sudo apt install ./Minomeet_0.1.34_amd64.deb`
- **AppImage:** `chmod +x ./Minomeet_0.1.34_amd64.AppImage && ./Minomeet_0.1.34_amd64.AppImage`

If an AppImage fails due to missing FUSE v2 libraries on newer distributions, install `libfuse2` or run with `--appimage-extract-and-run`.

## First-run setup wizard

Minomeet displays a guided setup flow on initial launch: 4 steps on macOS and 3 steps on Windows and Linux.

| Step | Screen | Purpose |
|---|---|---|
| 1 | Welcome | Overview of local recording, MOM generation, email drafting, and privacy defaults |
| 2 | Choose summary engine | Select **Local (Built-in Neural AI)** or **API Key** mode for external/custom endpoints |
| 3 | Download and connect | Downloads local `parakeet-tdt-0.6b-v3-int8` STT (~670 MB) + selected GGUF model in Local mode, or validates your provider API key and model list; also displays LGPL FFmpeg tools status |
| 4 | Permissions (macOS only) | Requests **Microphone** and **System Audio / Screen Capture** permissions with auto-refresh when returning from System Settings |

For systems with less than `14 GB` of RAM, the onboarding wizard recommends `qwen3.5:2b` (`1221` MiB) instead of `qwen3.5:4b` (`2614` MiB).

You can rerun onboarding cleanly at any time via **Settings -> General -> Reset Application, Cache & Installed Models**.

## System requirements

The application does not enforce hard minimum CPU or GPU gates in code. Verified platform and component baselines from manifests and documentation:

- **macOS:** macOS 11+ (`aarch64` Apple Silicon) or macOS 10.13+ (`x64` Intel); Metal acceleration enabled in release builds.
- **Windows:** Windows `x64` with WebView2 Runtime (pre-installed on Windows 11); Vulkan runtime recommended for GPU-accelerated Whisper.
- **Linux:** `x86_64` distribution with WebKitGTK 4.1 (`libwebkit2gtk-4.1`), PulseAudio or PipeWire (`libpulse0` / `libasound2`), and `libvulkan1`.
- **Disk space:** Application bundle plus ~670 MB for Parakeet v3 (`~1.0–2.6 GB` extra if using built-in GGUF summary models, plus local audio recordings if saved).
- **Memory guidance:** Built-in `qwen3.5:4b` auto-selects when detected system RAM is at least `14 GB`; `qwen3.5:2b` is selected below `14 GB`. Whisper models specify ~300 MB (`tiny-q5_1`) up to ~4 GB (`medium`, `large-v3-turbo`).
- **Minimum RAM / CPU baseline for full desktop concurrency:** **Not verified**.
