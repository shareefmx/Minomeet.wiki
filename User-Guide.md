# User guide

Complete guide to recording, transcribing, summarizing, managing meetings, configuring settings, and using desktop controls in Minomeet AI.

## Table of contents

- [Recording a live meeting](#recording-a-live-meeting)
- [Importing audio and video](#importing-audio-and-video)
- [Live transcript behavior](#live-transcript-behavior)
- [Naming a meeting](#naming-a-meeting)
- [Minutes of meeting and templates](#minutes-of-meeting-and-templates)
- [Editing notes and Enhance](#editing-notes-and-enhance)
- [Exports and action-item webhooks](#exports-and-action-item-webhooks)
- [Follow-up email drafting](#follow-up-email-drafting)
- [Ask Your Meetings AI](#ask-your-meetings-ai)
- [Meetings calendar (Google and Outlook)](#meetings-calendar-google-and-outlook)
- [AI Interpreter (Beta)](#ai-interpreter-beta)
- [Settings reference](#settings-reference)
- [Storage, backup, and updates](#storage-backup-and-updates)
- [Keyboard shortcuts and window behavior](#keyboard-shortcuts-and-window-behavior)

## Recording a live meeting

Click **Start Recording** in the left sidebar or from an active event on the **Home** or **Meetings** view. Minomeet captures microphone input and OS system audio simultaneously without joining your video call as a bot.

- **Controls:** Start, Pause, Resume, and Stop keep a single coherent recording timeline.
- **Stop flush:** Pressing **Stop** flushes any open audio segment and waits for pending transcription work so final spoken words are kept.
- **Audio capture backends:** Uses Core Audio tap or ScreenCaptureKit on macOS, WASAPI loopback on Windows, and PulseAudio / PipeWire (`48 kHz`) on Linux.
- **Optional raw saving:** Enable **Save Audio Recordings** under **Settings -> Recording** to archive audio files (`MP4`, `WAV`, or `WebM`) inside a timestamped meeting folder.

## Importing audio and video

Click **Import Recording** in the sidebar to transcribe existing media files (including `.mp3`, `.wav`, `.mp4`, `.mov`, and `.mkv`). Native code validates the file path, extracts audio tracks via the bundled LGPL `ffmpeg` sidecar when needed, applies VAD segmentation, and runs your active speech-to-text engine (`Parakeet` or `Whisper`).

## Live transcript behavior

During active recording, Minomeet displays timestamped speech lines as you speak:

- **In-progress preview:** Recognized words appear in an updating gray preview line at the active audio-time position.
- **Finalization triggers:** Lines finalize when you pause (`2000 ms` default), switch audio source (microphone vs system audio), or reach the max segment duration (`15 s` default). Finalized text replaces the preview in place.
- **Customization:** Adjust pause cut (`1 s`, `1.5 s`, `2 s`, `3 s`), max line length (`10 s`, `15 s`, `20 s`, `30 s`), and source-change splitting under **Settings -> Transcription**.

## Naming a meeting

When transcription finishes (unless disabled in **Settings -> General**), Minomeet prompts you with **Name This Meeting**.

![Name This Meeting modal showing transcript status and AI title suggestion button](images/02-record-name-640.webp)

You can enter a custom title (up to 120 characters), click **Suggest with AI** to derive a short title from the transcript, click **Skip (Use default)**, or click **Save & Generate Summary**.

## Minutes of meeting and templates

Minomeet turns transcripts into structured Minutes of Meeting (MOM) containing an executive summary, key decisions, and an action-items table.

![Split meeting notes view with timestamped transcript on the left and structured MOM report on the right](images/03-notes-mom-640.webp)

Five built-in templates ship inside `frontend/src-tauri/templates/`:

- `standard_meeting.json` — Standard Meeting Notes & MOM
- `daily_standup.json` — Daily Standup
- `project_sync.json` — Project Sync
- `retrospective.json` — Sprint / Project Retrospective
- `sales_marketing_client_call.json` — Sales / Marketing / Client Call

You can switch active templates directly on a note or create custom JSON-backed templates under **Settings -> Templates**.

## Editing notes and Enhance

Click inside the MOM editor to edit headings, bullets, action items, or participant tags directly. Use **Enhance** on transcript segments or summary blocks to refine wording using your selected AI model while keeping local edits saved in SQLite (`meeting_notes` and `summary_processes`).

## Exports and action-item webhooks

Use **Export MOM** or **More Actions** in the meeting detail toolbar to save or share notes cleanly:

- **Document exports:** **PDF**, **Word (`.docx`)**, **Markdown (`.md`)**, and print view.
- **Webhooks:** Optionally forward user-selected action items to a user-configured HTTPS endpoint (or loopback HTTP for local automation).

## Follow-up email drafting

Click **Email Draft** from a meeting note to generate an editable recap based on your MOM content.

![Generate Follow-Up Email Draft modal with tone presets and editable message body](images/04-email-640.webp)

Choose between **Professional**, **Concise**, and **Action-Oriented** tone presets, edit the subject or body directly, **Copy** to clipboard, or click **Open in mail app**.

## Ask Your Meetings AI

Open **Ask Your Meetings** from the sidebar or click **Ask AI** inside a note to query transcripts and summaries in natural language.

![Ask Your Meetings AI modal showing scope selector and quick prompt buttons](images/05-ask-640.webp)

- Switch the **Scope** dropdown between the current meeting and your saved local archive.
- Use quick prompts (*Summarize this meeting*, *What decisions were agreed on?*, *List all action items & assignees*) or type a custom question.

## Meetings calendar (Google and Outlook)

Connect a Google Calendar or Microsoft Outlook account under **Settings -> Meetings** (using read-only PKCE OAuth) to view upcoming events in the **Meetings** screen:

- **Read-only scopes:** Google uses `calendar.readonly`; Microsoft uses `Calendars.Read`. Minomeet never creates, modifies, or deletes events.
- **Navigation:** Switch across days/week strip with **Record**, **Join** (validated allowlisted URLs), or **Record & Join**.
- **Privacy boundary:** Cached event headers omit descriptions and attendee email lists, and calendar data is never sent to AI providers.

## AI Interpreter (Beta)

> **Beta:** Live speech interpretation waits for each spoken sentence to complete before translating, adding roughly **2 to 5 seconds** of latency.

Access **AI Interpreter** from the left sidebar or configure defaults under **Settings -> AI Interpreter**:

- **Supported languages (25):** Same 25 European languages supported by `Parakeet TDT 0.6B v3`: `bg`, `hr`, `cs`, `da`, `nl`, `en`, `et`, `fi`, `fr`, `de`, `el`, `hu`, `it`, `lv`, `lt`, `mt`, `pl`, `pt`, `ro`, `ru`, `sk`, `sl`, `es`, `sv`, `uk`. Estonian (`et`), Latvian (`lv`), and Maltese (`mt`) default to **Subtitles Only** unless an OS TTS voice is installed.
- **Modes:** `Incoming Only` (spoken translated audio + subtitles) or `Subtitles Only`.
- **Headphone requirement:** Use headphones or earbuds. Playing translated speech through speakers lets your microphone pick it up and causes repeated feedback loops. A modal warning blocks speaker start unless overridden.
- **Echo protection and diagnostics:** Built-in NLMS playback reference + synthetic audio guard toggle, plus live `P50` / `P95` / `P99` latency reporting (`targetDelayExceeded` alert if `P50 > 5000 ms`).

## Settings reference

The **Settings** screen is organized into 8 tabs:

| Tab | Key controls |
|---|---|
| Recording | Capture source (`Mixed Audio`, `Microphone Only`, `System Audio Only`); `Test Microphone` with 16-band EQ; `Noise Suppression`, `Acoustic Echo Cancellation (AEC)`, `Auto Gain Control (AGC)`; `Save Audio Recordings`, folder chooser, notification toggle; Microphone & System Audio device pickers; macOS backend (`ScreenCaptureKit` 12.3+ / `Core Audio` 14.4+); container (`MP4`, `WAV`, `WebM`) & bitrate (`128k`, `256k`, `320k`) |
| Transcription | Active engine badge & `Run Diagnostics & Test`; Downloaded vs Available model catalog (`Parakeet` and `Whisper`) with download/pause/resume/delete; `Pause before closing a line` (`1 s`–`3 s`), `Max line length` (`10 s`–`30 s`), `Start a new line when the speaker changes` |
| AI Model | Provider selector (8 providers: `Built-in Neural AI`, `Ollama`, `OpenAI`, `Anthropic`, `Google Gemini`, `Groq`, `OpenRouter`, `Custom OpenAI-Compatible`), Model selector, Endpoint URL + `Fetch Models`, masked API Key storage, built-in GGUF download manager (`Qwen 3.5 4B`), `Test Connection`, `Save AI Model Settings` |
| Summary | `Auto Summary on Meeting Conclude`; component toggles (`Executive Summary`, `Action Items Matrix`, `Key Decisions`); `Audio Transcription Language` & `Summary Output Language` |
| Templates | Built-in vs Custom template filter & search, `+ Make Your Own Template` modal (sections: `text`, `bullets`, `table`, `numbered`; colors; instructions), live A4 preview modal |
| Meetings | Google & Outlook account connect/reconnect/sign out; default view, `12h`/`24h`/system time format, week start day, show cancelled/all-day toggles, auto-refresh (`Off`, `5 min`, `15 min`); reminder toggle & lead time (`1`, `5`, `10`, `15 min`); join prompt/button toggles; `Use system keychain for sign-in tokens`, `Clear Cache`, `Sign Out & Clear All` |
| AI Interpreter | `My Language` & `Participant Language` selectors (25 Parakeet languages), OS voice check, mode (`Incoming Only`, `Subtitles Only`), `Original audio level` & `Translated voice level` sliders/mutes, loopback setup tip, voice/pitch (`0.50x`–`2.00x`)/speed (`0.50x`–`2.00x`), audio ducking, mic/speaker tests, audio saving checkboxes, NLMS echo protection checkbox, live `P50`/`P95`/`P99` telemetry |
| General | `Audio Tools` (`LGPL FFmpeg` status/download/re-verify); Desktop & startup update notifications; `Ask to Name Meetings after Transcription`; `Verify Storage Integrity` + Copy/Open cards (`Audio Files` + orphan folder scanner, `AI Models`, `Database (SQLite)`); `Auto-Purge Raw Audio Recordings` (`Off`, `30`, `50`, `90 Days`); `Export Backup (JSON)` & `Restore from Backup`; `Check Updates & About`; `Interface Language` (`10` UI locales incl. RTL Arabic); `Reset Application, Cache & Installed Models` |

## Storage, backup, and updates

- **Verify storage:** Under **Settings -> General -> Local Storage & Data Verification**, click **Verify Storage Integrity** to inspect SQLite health (`meeting_minutes.sqlite`) and scan for orphan audio folders.
- **SQLite upgrades:** Schema updates run forward-only migrations and save up to 3 automatic pre-upgrade `.bak` snapshots beside the database.
- **In-app updates:** Minomeet checks `https://github.com/shareefmx/Minomeet/releases/latest/download/latest.json` (when startup checks are enabled or from **About -> Check for Updates**), verifies signatures against Minisign public key `4A2116F4E71DB7E9`, and fails closed if validation fails. Versions `<= 0.1.30` require a one-time manual install of `v0.1.31+` over the existing app; Linux `.deb` packages always require manual `apt install`.

## Keyboard shortcuts and window behavior

No global OS-wide Tauri shortcuts are registered; keyboard bindings work inside the active Minomeet window:

| Context | Keys | Action |
|---|---|---|
| Notes / Summary editor | `Ctrl/Cmd + Z`, `Ctrl/Cmd + Shift + Z` | Undo / redo edits |
| Multi-selected summary blocks | `Ctrl/Cmd + C`, `Delete` / `Backspace` | Copy or delete selected blocks |
| Meetings screen | `ArrowLeft`, `ArrowRight`, `T` | Previous day, next day, jump to Today |
| Settings tabs | `ArrowLeft`, `ArrowRight`, `Home`, `End` | Switch tabs |
| Onboarding / Forms | `Enter`, `Escape` / `ArrowLeft` | Advance step or dismiss modals |

**Window and system tray behavior:**

- Default main window size is `1100 x 700` (minimum `800 x 560`). Only one running desktop instance is permitted (`tauri-plugin-single-instance`).
- Closing the main window intercepts close, hides the window to the **System Tray** (`main-tray`), and keeps background recording/tray controls active.
- Click the Dock icon (macOS) or **Open Main Window** in the tray to restore the window; use **Quit** in the tray menu to exit completely. Focusing the window refreshes connected calendars automatically.
