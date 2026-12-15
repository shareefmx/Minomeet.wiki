# Troubleshooting

User troubleshooting steps for macOS Gatekeeper warnings, audio permissions, model downloads, sign-in errors, transcript/summary failures, storage checks, and bug reporting.

## Table of contents

- [macOS unverified developer or damaged message](#macos-unverified-developer-or-damaged-message)
- [Microphone and system audio permissions](#microphone-and-system-audio-permissions)
- [Model download problems](#model-download-problems)
- [Calendar sign-in is not configured](#calendar-sign-in-is-not-configured)
- [Transcript or summary issues](#transcript-or-summary-issues)
- [Verify local storage and audio files](#verify-local-storage-and-audio-files)
- [Where application logs live](#where-application-logs-live)
- [How to report a bug](#how-to-report-a-bug)

## macOS unverified developer or damaged message

- **"Cannot verify developer":** Minomeet macOS builds are ad-hoc signed without paid Apple notarization. After verifying `SHA256SUMS.txt` and dragging Minomeet to **Applications**, open **System Settings -> Privacy & Security -> Security** and click **Open Anyway**.
- **"App is damaged" or checksum mismatch:** Stop and delete the downloaded DMG/app. Do **not** blindly clear quarantine attributes on an unverified file. Re-download from [GitHub Releases](https://github.com/shareefmx/Minomeet/releases/latest) and verify `shasum -a 256 -c SHA256SUMS.txt --ignore-missing` before proceeding. (If an in-app manual fallback with a verified checksum instructs removing quarantine from a clean `/Applications/Minomeet.app`, confirm the hash first.)
- **Windows SmartScreen / Linux AppImage FUSE:** Windows installers lack an Authenticode publisher signature; confirm SHA-256 first and never disable SmartScreen on corruption warnings. On Linux distributions without FUSE v2, install `libfuse2` or run `./Minomeet_*.AppImage --appimage-extract-and-run`.

## Microphone and system audio permissions

- **macOS:** Recording and AI Interpreter require both **Microphone** and **Screen & System Audio Recording** (`System Settings -> Privacy & Security`). If macOS silently denies capture callbacks, grant permissions, restart Minomeet if prompted by macOS, and click **Test Microphone** in **Settings -> Recording**. If ScreenCaptureKit audio stalls, test switching the backend toggle to **Core Audio (macOS 14.4+)**.
- **Linux:** Ensure `pipewire-pulse` or `pulseaudio` is running (`pactl info`). Monitor sources for system audio require PulseAudio/PipeWire server access.
- **Windows:** Audio capture relies on WASAPI loopback (`Not verified` interactively on hardware). Check active output device selection in **Settings -> Recording**.

## Model download problems

- Model downloads (`Parakeet`, `Whisper`, built-in `GGUF`, and `LGPL FFmpeg`) come from Hugging Face and GitHub Releases over HTTPS. Check network connectivity and free disk space (`~670 MB` for Parakeet; up to `~2.6 GB` for `qwen3.5:4b`).
- Use the download card's **Pause / Resume / Retry / Cancel** controls in **Settings -> Transcription**, **Settings -> AI Model**, or **Settings -> General -> Audio Tools**.
- If a partial download is corrupted, delete the model from **Settings -> Transcription -> Downloaded Models** or open **Models Folder** (`<AppData>/models/`) and remove incomplete `.tmp`/partial files before retrying.

## Calendar sign-in is not configured

- If connecting Google Calendar or Outlook says sign-in is not configured, you may be running a custom source build compiled without `MINOMEET_GOOGLE_CLIENT_ID` / `MINOMEET_MICROSOFT_CLIENT_ID` (and `MINOMEET_GOOGLE_CLIENT_SECRET` for Google Desktop PKCE). Install an official release build from GitHub Releases or configure OAuth credentials per `docs/GOOGLE_OAUTH_SETUP.md` when building from source.
- Check that browser redirects to `127.0.0.1:<port>` (Google) or `localhost:<port>` (Microsoft) are not blocked by a local firewall during the 180-second loopback window.

## Transcript or summary issues

- **No recognized text during recording:** Open **Settings -> Transcription**, verify an active model (`Parakeet` or `Whisper`) is installed, and click **Run Diagnostics & Test**. Verify input meter movement under **Settings -> Recording -> Test Microphone**.
- **Video or audio file import fails:** Open **Settings -> General -> Audio Tools** and click **Re-verify** to ensure the bundled LGPL `ffmpeg` sidecar is intact.
- **Lines split too early or too late:** Adjust **Pause before closing a line** (`1 s`–`3 s`) and **Max line length** (`10 s`–`30 s`) in **Settings -> Transcription**.
- **Summary generation or Ask AI fails:** Open **Settings -> AI Model** and click **Test Connection**. If using **Built-in Neural AI**, confirm a GGUF model shows `Installed`; if using **Ollama**, confirm `http://127.0.0.1:11434` is running; if using a cloud provider, re-enter your API key and run **Fetch Models**.
- **AI Interpreter feedback loop:** Plug in headphones or earbuds and enable **Enable echo protection (NLMS playback reference + synthetic audio guard)** in **Settings -> AI Interpreter**.

## Verify local storage and audio files

1. Open **Settings -> General -> Local Storage & Data Verification**.
2. Click **Verify Storage Integrity** to check `meeting_minutes.sqlite`.
3. Under **Audio Files**, click **Scan for orphan folders** to find audio directories not linked in SQLite and either **Import as meeting** or **Move selected to Trash**.

## Where application logs live

| OS | Log directory |
|---|---|
| macOS | `~/Library/Application Support/ai.minomeet.desktop/logs` (`logs-dev` in debug builds) |
| Windows | `%APPDATA%\ai.minomeet.desktop\logs` (`logs-dev` in debug builds) |
| Linux | `~/.local/share/ai.minomeet.desktop/logs` (`logs-dev` in debug builds) |

Up to `5` release log files (`10 MB` max each) are kept automatically.

## How to report a bug

Open an issue using the structured templates at [GitHub Issues](https://github.com/shareefmx/Minomeet/issues/new/choose).

Include:

1. Minomeet version (found in **About** or **Settings -> General**).
2. Operating system, CPU architecture (`aarch64` or `x64`), and installer package format.
3. Exact reproduction steps and sanitized log lines (remove any personal emails, calendar event titles, transcripts, or folder usernames before posting).

For security bugs, report privately instead via [GitHub Security Advisories](https://github.com/shareefmx/Minomeet/security/advisories/new) or email `shareef@minomeet.in`.
