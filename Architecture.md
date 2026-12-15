# Architecture

Technical overview of Minomeet AI's Tauri v2 webview/Rust separation, audio recording and import pipelines, summary processing, OAuth flow, and SQLite data model. Detailed source-level documentation lives under [docs/](https://github.com/shareefmx/Minomeet/tree/main/docs) in the repository.

## Table of contents

- [System context](#system-context)
- [Desktop containers](#desktop-containers)
- [Recording pipeline](#recording-pipeline)
- [Media import pipeline](#media-import-pipeline)
- [Summary and MOM pipeline](#summary-and-mom-pipeline)
- [Calendar OAuth PKCE flow](#calendar-oauth-pkce-flow)
- [SQLite data model](#sqlite-data-model)

## System context

The static Next.js export (`frontend/out`) runs inside Tauri's native WebView and communicates with the Rust backend (`app_lib`) across `invoke` commands (`287` registered commands) and asynchronous Tauri events (`63` emitted event names).

```mermaid
flowchart LR
  Person[Meeting user] --> UI[Next.js React UI frontend/src]
  UI --> IPC[Tauri invoke and event IPC]
  IPC --> Native[Rust backend frontend/src-tauri/src/lib.rs]
  Native --> Local[SQLite, recordings, downloaded models]
  Native --> OS[Audio devices, permissions, notifications]
  Native --> Model[Local Whisper, Parakeet ONNX, llama-helper]
  Native --> AI[OpenAI, Anthropic, Gemini, Groq, OpenRouter, Ollama]
  Native --> Calendar[Google Calendar and Microsoft Graph]
  UI --> Hook[Optional action-item HTTPS webhook]
```

## Desktop containers

Rust owns all filesystem access, SQLite connections, native audio hardware capture, OAuth loopback HTTP sockets, credential stores, and bundled native helpers (`ffmpeg` and `llama-helper`).

```mermaid
flowchart TB
  subgraph App[Minomeet desktop process boundary]
    Webview[Next.js static export in Tauri WebView]
    Rust[app_lib Rust commands and services]
    DB[(SQLite meeting_minutes.sqlite)]
    Files[(Recordings, models, preferences)]
    Whisper[whisper-rs + ONNX Runtime Parakeet]
    Llama[llama-helper sidecar]
    FFmpeg[ffmpeg LGPL sidecar]
    Webview <-->|invoke / event| Rust
    Rust --> DB
    Rust --> Files
    Rust --> Whisper
    Rust --> Llama
    Rust --> FFmpeg
  end
  Rust --> AudioOS[CPAL / Core Audio / ScreenCaptureKit / WASAPI / PulseAudio]
  Rust --> Remote[User-selected AI and Calendar HTTPS endpoints]
```

## Recording pipeline

Live recording combines microphone and system audio capture (or captures a single selected input), routes audio through VAD segmentation and a single `SegmentCutter`, runs non-blocking partial and final transcription workers, and saves audio checkpoints alongside SQLite transcripts.

```mermaid
flowchart LR
  UI[RecordingControls.tsx] --> Service[recordingService.ts]
  Service --> Cmd[start_recording_with_devices_and_meeting]
  Cmd --> Capture[audio/capture + audio/recording_commands.rs]
  Capture --> Devices[Mic + System Audio CPAL / Core Audio / Pulse]
  Capture --> Cutter[audio/pipeline VAD & SegmentCutter]
  Cutter -->|partial & final chunks| Worker[audio/transcription/worker.rs]
  Worker -->|Parakeet or Whisper| DB[(transcripts in SQLite)]
  Worker -->|segment events| UI
  Capture --> Saver[audio/recording_saver.rs & incremental_saver.rs]
  Saver --> Disk[(Meeting folder & audio files)]
```

## Media import pipeline

Importing audio or video invokes validation (`select_and_validate_audio_command`, `start_import_audio_command`), extracts unsupported containers via bundled LGPL `ffmpeg` when necessary, decodes PCM via `Symphonia`, segments speech with Silero VAD, and persists transcripts cleanly.

```mermaid
flowchart LR
  UI[ImportAudioModal.tsx] --> Cmd[start_import_audio_command]
  Cmd --> Job[audio/import.rs ImportJob]
  Job --> FFmpeg[ffmpeg sidecar extraction if needed]
  Job --> Decoder[audio/decoder.rs and Symphonia]
  Job --> VAD[audio/vad.rs Silero VAD]
  VAD --> STT[Parakeet ONNX or Whisper engine]
  STT --> DB[(meetings and transcripts tables)]
  Job --> Folder[(Meeting folder and metadata.json)]
  Job --> Events[import-progress / import-complete / import-error]
```

## Summary and MOM pipeline

Summary generation chunks long transcripts against template schemas, routes prompts through `llm_client.rs` (local `llama-helper` / `Ollama` or selected cloud BYOK endpoint), tracks progress via `summary_processes`, and emits live progress updates.

```mermaid
flowchart LR
  UI[NotesScreen.tsx & useSummaryGeneration.ts] --> Cmd[api_generate_structured_mom]
  Cmd --> MOM[summary/structured_mom.rs]
  MOM --> Chunk[summary/processor.rs & JSON templates]
  Chunk --> LLM[summary/llm_client.rs]
  LLM --> Local[llama-helper GGUF / local Ollama]
  LLM --> Cloud[Selected Cloud API Provider]
  MOM --> DB[(summary_processes & transcripts)]
  MOM --> Events[mom_generation_progress]
```

## Calendar OAuth PKCE flow

Calendar connections authenticate in the user's browser using OAuth 2.0 PKCE (`S256`) and a random `state` validated by an ephemeral loopback HTTP listener in `calendar/oauth.rs`.

```mermaid
sequenceDiagram
  actor User
  participant UI as ConnectCalendarModal
  participant Rust as calendar/commands.rs
  participant Loopback as oauth.rs loopback listener
  participant Provider as Google or Microsoft OAuth
  participant Store as token_store.rs AES-256-GCM
  User->>UI: Connect calendar account
  UI->>Rust: calendar_start_sign_in
  Rust->>Loopback: Generate PKCE + state & bind loopback port
  Rust->>Provider: Open HTTPS authorize URL
  Provider-->>Loopback: Redirect with code and state
  Loopback->>Rust: Verify state & deliver code
  Rust->>Provider: Exchange code + code_verifier (+ desktop client secret for Google)
  Rust->>Store: Encrypt tokens with AES-256-GCM (or OS keychain)
  Rust-->>UI: calendar-sign-in-result
  UI->>Rust: calendar_fetch_events
  Rust->>Provider: Fetch read-only calendar window
  Rust->>UI: Return locally cached events
```

## SQLite data model

Sixteen forward-only migrations (`frontend/src-tauri/migrations/`) define 13 durable tables and 1 view (`transcript_segments`):

```mermaid
erDiagram
  meetings ||--o{ transcripts : contains
  meetings ||--o| summary_processes : summarizes
  meetings ||--o| transcript_chunks : caches
  meetings ||--o| meeting_notes : stores_notes
  calendar_accounts ||--o{ calendar_events_cache : caches
  interpreter_sessions ||--o{ interpreter_segments : emits

  meetings {
    string id PK
    string title
    string created_at
    string folder_path
    real duration
  }
  transcripts {
    string id PK
    string meeting_id FK
    string transcript
    string timestamp
    real audio_start_time
    real audio_end_time
  }
  summary_processes {
    string meeting_id PK
    string status
    string result
    integer chunk_count
  }
  meeting_notes {
    string meeting_id PK
    string notes_markdown
    string notes_json
  }
  calendar_accounts {
    string id PK
    string provider
    string email
    string status
  }
  calendar_events_cache {
    string id PK
    string account_id FK
    string title
    string start_time
    string join_url
  }
  interpreter_sessions {
    string id PK
    string my_language
    string participant_language
    string processing_mode
  }
  interpreter_segments {
    string id PK
    string session_id FK
    integer sequence_number
    integer revision
    string original_text
    string translated_text
  }
```

For full per-column schema definitions, see [docs/04-data-and-storage.md](https://github.com/shareefmx/Minomeet/blob/main/docs/04-data-and-storage.md) and [docs/05-tauri-commands-and-events.md](https://github.com/shareefmx/Minomeet/blob/main/docs/05-tauri-commands-and-events.md).
