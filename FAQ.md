# FAQ

Frequently asked questions about Minomeet AI based on the repository source code and documentation.

## Table of contents

- [Is Minomeet AI free and open source?](#is-minomeet-ai-free-and-open-source)
- [Does Minomeet work completely offline?](#does-minomeet-work-completely-offline)
- [Does a bot join my video calls?](#does-a-bot-join-my-video-calls)
- [Where is all my data stored?](#where-is-all-my-data-stored)
- [Do I need an API key to use Minomeet?](#do-i-need-an-api-key-to-use-minomeet)
- [Which speech-to-text models are built in?](#which-speech-to-text-models-are-built-in)
- [Which languages are supported?](#which-languages-are-supported)
- [Why is AI Interpreter marked Beta?](#why-is-ai-interpreter-marked-beta)
- [Why does macOS or Windows show a security warning on first launch?](#why-does-macos-or-windows-show-a-security-warning-on-first-launch)
- [Do I need permission from meeting participants before recording?](#do-i-need-permission-from-meeting-participants-before-recording)
- [Is my meeting database encrypted on disk?](#is-my-meeting-database-encrypted-on-disk)
- [How do Windows and Linux builds differ from macOS?](#how-do-windows-and-linux-builds-differ-from-macos)
- [Can I connect Google Calendar or Outlook without calendar data leaving my device?](#can-i-connect-google-calendar-or-outlook-without-calendar-data-leaving-my-device)
- [How do I back up or completely uninstall Minomeet?](#how-do-i-back-up-or-completely-uninstall-minomeet)

## Is Minomeet AI free and open source?

Yes. Minomeet AI is distributed under the permissive **MIT License**. There are no subscriptions, seat fees, or feature paywalls. Third-party sidecars and libraries keep their own upstream notices (`THIRD_PARTY_NOTICES.md`), including LGPL FFmpeg.

## Does Minomeet work completely offline?

Yes, once you have downloaded a local speech model (`Parakeet` or `Whisper`) and either downloaded a built-in `GGUF` summary model (`qwen3.5` / `gemma3`) or configured local `Ollama`. No Minomeet cloud backend is used for recording, transcription, summarization, search, or exports. Internet access is only required when downloading models, checking for GitHub updates, connecting calendars, or using an external cloud AI provider.

## Does a bot join my video calls?

No. Minomeet captures microphone input and OS system audio locally via Core Audio / ScreenCaptureKit (macOS), WASAPI loopback (Windows), or PulseAudio / PipeWire (Linux). No virtual participant enters your Zoom, Google Meet, Microsoft Teams, or browser session.

## Where is all my data stored?

All meeting metadata, transcripts, MOM notes, settings, and cached calendar headers live locally inside `meeting_minutes.sqlite` in your OS application-data folder (`~/Library/Application Support/ai.minomeet.desktop/` on macOS, `%APPDATA%\ai.minomeet.desktop\` on Windows, `~/.local/share/ai.minomeet.desktop/` on Linux). Audio recordings (when enabled) are saved under your OS media/documents directory or custom configured folder.

## Do I need an API key to use Minomeet?

No. In the setup wizard and **Settings -> AI Model**, you can select **Built-in Neural AI (Local)** (`qwen3.5:2b`, `qwen3.5:4b`, `gemma3:1b`, `gemma3:4b` via bundled `llama-helper`) or local **Ollama**. API keys are only needed if you choose OpenAI, Anthropic, Google Gemini, Groq, OpenRouter, or a custom OpenAI-compatible server.

## Which speech-to-text models are built in?

Minomeet offers downloadable local ONNX **Parakeet** (`parakeet-tdt-0.6b-v3-int8`, recommended default, ~670 MB) and local GGML **Whisper** models (`tiny`, `base`, `small`, `medium`, `large-v3-turbo`, and quantized variants) via `whisper-rs`. Optional cloud STT providers (`Deepgram`, `ElevenLabs`, `OpenAI`, `Groq`) are also configurable in the database settings schema.

## Which languages are supported?

- **Interface (UI):** 10 languages (`en`, `ml`, `hi`, `ta`, `es`, `de`, `fr`, `ja`, `ko`, `ar` with RTL layout).
- **Parakeet & AI Interpreter (Beta):** 25 European languages (`bg`, `hr`, `cs`, `da`, `nl`, `en`, `et`, `fi`, `fr`, `de`, `el`, `hu`, `it`, `lv`, `lt`, `mt`, `pl`, `pt`, `ro`, `ru`, `sk`, `sl`, `es`, `sv`, `uk`). Indian, East Asian, and Arabic languages are excluded from AI Interpreter Beta.
- **Whisper:** Auto-detect (`auto`) plus ISO language codes supported by multi-language Whisper GGML models (Settings exposes English and Auto-detect in the primary dropdown; `whisper-tiny` / `base` / `small` / `medium` support multilingual models).

## Why is AI Interpreter marked Beta?

Live interpretation uses local Parakeet transcription + translation + OS TTS playback, which intentionally waits for sentence completion before translating and adds roughly **2 to 5 seconds of delay**. Headphones are strongly recommended to avoid microphone audio feedback loops, and three languages (`et`, `lv`, `mt`) default to subtitles-only unless an OS voice is installed.

## Why does macOS or Windows show a security warning on first launch?

Minomeet is independently maintained without paid Apple Developer Program notarization or a paid Windows Authenticode certificate. Always verify your installer's SHA-256 hash against `SHA256SUMS.txt` on the official release before approving it in macOS **System Settings -> Privacy & Security** or Windows SmartScreen. See [Getting started](Getting-Started) and [Troubleshooting](Troubleshooting).

## Do I need permission from meeting participants before recording?

Yes, you are responsible for complying with applicable call-recording, consent, and privacy laws in your jurisdiction and informing participants when recording calls. Minomeet provides local recording capture and does not provide legal advice.

## Is my meeting database encrypted on disk?

Provider API keys are stored in your OS credential store (macOS Keychain, Windows Credential Manager, or Linux Secret Service), and OAuth calendar tokens are encrypted with **AES-256-GCM** (`0600` file permissions on Unix). However, `meeting_minutes.sqlite` (meetings, transcripts, MOM documents) and raw audio recordings are stored unencrypted on your local disk, relying on full-disk encryption (such as FileVault or BitLocker) and OS user permissions.

## How do Windows and Linux builds differ from macOS?

Automated CI builds release installers for macOS (`aarch64` & `x64`), Windows (`x64` MSI/EXE), and Linux (`x64` `.deb`/`.AppImage`). macOS supports `Metal`, Windows runs `llama-helper` CPU-only while using Vulkan/ONNX Runtime for speech, and Linux uses Vulkan + PulseAudio/PipeWire. Note that interactive desktop verification on Windows and Linux hardware is currently marked **Not verified** in project docs, so those builds should be treated as Beta.

## Can I connect Google Calendar or Outlook without calendar data leaving my device?

Yes. Calendar integration uses read-only scopes (`calendar.readonly` / `Calendars.Read`) via a local OAuth 2.0 PKCE loopback server (`127.0.0.1` / `localhost`). Cached event headers are stored locally in SQLite without event descriptions or attendee email lists, and calendar data is never sent to AI providers or any Minomeet server.

## How do I back up or completely uninstall Minomeet?

- **Backup:** Use **Settings -> General -> Export Backup (JSON)** or copy `meeting_minutes.sqlite` and your recordings folder directly (note that JSON restore writes meetings to `localStorage` and does not restore raw audio files, AI models, or keys; see [Roadmap and limitations](Roadmap-and-Limitations)).
- **Clean Reset / Uninstall:** Run **Settings -> General -> Reset Application, Cache & Installed Models** (optionally deleting raw audio) before moving the app binary to Trash / uninstalling via Windows Settings or `apt remove minomeet`.
