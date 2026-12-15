# Roadmap and limitations

Current documented limitations, Beta features, platform verification status, and known codebase gaps observed in `docs/` and source files. No unpromised release dates are listed.

## Table of contents

- [Platform signing and verification status](#platform-signing-and-verification-status)
- [Beta features](#beta-features)
- [Documented functional and technical limitations](#documented-functional-and-technical-limitations)
- [Tracked quality and engineering directions](#tracked-quality-and-engineering-directions)

## Platform signing and verification status

| Area | Current state | Notes |
|---|---|---|
| macOS Apple Silicon (`aarch64`) | Built and released (`v0.1.34`) | Ad-hoc signed (`-`), not Apple Developer ID signed or notarized; Gatekeeper requires one-time approval (`Open Anyway`) |
| macOS Intel (`x86_64`) | Built and released (`v0.1.34`) | Ad-hoc signed, not notarized; interactive runtime behavior **Not verified** (`docs/README.md`) |
| Windows `x64` (`.exe` / `.msi`) | Built and released (`v0.1.34`) | Beta / runtime **Not verified** on physical hardware; unsigned (no Authenticode publisher signature) |
| Linux `x86_64` (`.deb` / `.AppImage`) | Built and released (`v0.1.34`) | Beta / runtime **Not verified** on physical hardware; no RPM package attached; `.deb` requires manual `apt` upgrade |
| Windows ARM64 / Linux ARM64 | Unsupported | Not present in CI or release matrices |

## Beta features

- **AI Interpreter (Beta):** Supports 25 European languages from `Parakeet TDT 0.6B v3` (`et`, `lv`, `mt` default to subtitles-only unless an OS voice is installed). Excludes Indian, East Asian, and Arabic languages in Beta, introduces ~2 to 5 seconds of sentence-level translation delay, and requires headphones to prevent microphone feedback.

## Documented functional and technical limitations

From `docs/11-known-issues-and-limitations.md`, `docs/QUALITY_REPORT.md`, and `CHANGELOG.md`:

- **Backup and restore parity:** **Settings -> General -> Export Backup (JSON)** exports meeting notes, templates, and sanitized settings, but **Restore from Backup** writes restored meetings into `localStorage` rather than SQLite and does not restore raw audio files, models, calendar tokens, or keychain credentials.
- **Audio purge behavior:** `purgeRecordings` clears meeting `audioPath` references and estimates `18 MB` per item rather than deleting raw recording folders from disk; use **Settings -> General -> Reset Application** or clean folders manually via **Open Folder**.
- **Database and audio encryption:** API keys live in OS credential stores and calendar tokens use `AES-256-GCM`, while `meeting_minutes.sqlite`, raw audio recordings, and downloaded models are stored unencrypted on disk.
- **Updater key migration baseline:** Versions `<= 0.1.30` use an older signing key and cannot auto-update to `v0.1.31+` (`4A2116F4E71DB7E9`); one-time manual installation over the existing app is required.
- **Unwired UI IPC references:** Five literal frontend command strings (`api_get_auto_generate_setting`, `builtin_ai_get_models_directory`, `check_microphone_permission`, `check_system_audio_permission`, `open_system_settings_pane`) are not registered in `generate_handler!`, and `'beta'` exists in the `SettingsTab` type without a rendered Settings tab.
- **Branch coverage:** Codecov collects line coverage across `frontend` (`91.10%` in 2026-12-13 report) and `backend` (`75.94%`), whereas branch coverage is unmeasured (`Not verified`).
- **Stale manifest field:** Root `frontend/package.json` still retains `"main": "electron/main.js"` although the desktop application is entirely Tauri v2.

## Tracked quality and engineering directions

Detailed security/quality roadmaps and ADRs are maintained in the repository under [docs/ROADMAP.md](https://github.com/shareefmx/Minomeet/blob/main/docs/ROADMAP.md) and [docs/adr/](https://github.com/shareefmx/Minomeet/tree/main/docs/adr). Priorities documented in repository files include:

- Raising Rust backend test coverage toward the `85%` Codecov project target while adding interactive QA verification across Intel macOS, Windows `x64`, and Linux `x86_64`.
- Securing funding/sponsorship for Apple Developer ID notarization and Windows Authenticode signing to remove OS Gatekeeper and SmartScreen warnings.
- Expanding SQLite-backed backup restoration and language support for AI Interpreter as upstream speech models permit.
