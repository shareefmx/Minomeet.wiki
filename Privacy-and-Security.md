# Privacy and security

Security architecture, local storage boundaries, credential encryption, network host inventory, consent guidance, and vulnerability reporting.

## Table of contents

- [Core privacy principles](#core-privacy-principles)
- [Local storage and encryption](#local-storage-and-encryption)
- [Calendar OAuth token security](#calendar-oauth-token-security)
- [Outbound network hosts](#outbound-network-hosts)
- [Recording consent and legal notice](#recording-consent-and-legal-notice)
- [Reporting security vulnerabilities](#reporting-security-vulnerabilities)

## Core privacy principles

- **No Minomeet cloud backend:** Recording, speech recognition, local LLM inference, search, and document exports operate locally with zero Minomeet-hosted processing servers.
- **Zero telemetry:** `analytics.rs` tracks local UI session state only and contains no outbound analytics HTTP transport.
- **No bots:** Calls are recorded directly via OS audio APIs without adding participants to video meetings.

## Local storage and encryption

| Artifact | Storage location (`<AppData>` per OS) | Protection at rest |
|---|---|---|
| SQLite database (`meeting_minutes.sqlite`, WAL, snapshots) | macOS: `~/Library/Application Support/ai.minomeet.desktop/` · Windows: `%APPDATA%\ai.minomeet.desktop\` · Linux: `~/.local/share/ai.minomeet.desktop/` | Unencrypted SQLite; protected by OS user permissions and OS full-disk encryption (FileVault / BitLocker / LUKS) |
| Raw audio recordings | macOS: `~/Movies/minomeet-recordings` · Windows: `%USERPROFILE%\Music\minomeet-recordings` · Linux: `~/Documents/minomeet-recordings` (or custom path) | Unencrypted media files; optional 30/50/90-day auto-purge setting (`Settings -> General`) |
| AI/STT API keys | OS Keychain / Credential Manager / Secret Service (`summary/keychain.rs`) | OS credential store; never included in JSON backups or WebView state |
| Calendar OAuth tokens | `<AppData>/calendar_tokens.enc` + `<AppData>/calendar.key` (`0600` on Unix) or optional OS Keychain | Encrypted locally with **AES-256-GCM** (`MMENC` v2 envelope, 96-bit `OsRng` nonces, `zeroize` on drop) |
| Downloaded AI/STT models | `<AppData>/models/` (`parakeet/`, `summary/`, root for Whisper) | Unencrypted local model files |
| Application logs | `<AppData>/logs` (up to 5 files x 10 MB; `logs-dev` in debug builds) | Local rotated log files |

## Calendar OAuth token security

- Both Google and Microsoft Calendar integrations use **OAuth 2.0 with PKCE (`S256`)** and random 24-byte `state` parameters over an ephemeral loopback listener (`127.0.0.1` for Google; `localhost` for Microsoft, 180s timeout).
- **Scopes requested:**
  - **Google:** `calendar.readonly`, `openid`, `userinfo.email`, `userinfo.profile` (`docs/PRIVACY_POLICY.md` and `calendar/google.rs`; note the public website privacy page summarizes this as `calendar.events.readonly`). Access is restricted to the user's primary calendar and never written or shared with AI providers.
  - **Microsoft:** `openid`, `profile`, `email`, `offline_access`, `User.Read`, `Calendars.Read`.
- `calendar_events_cache` stores event summaries, times, organizer display metadata, and validated join URLs, intentionally omitting event descriptions and attendee email lists.

## Outbound network hosts

`build_hardened_http_client` (`utils.rs`) enforces TLS 1.2+, disables `Referer` headers, caps redirects at 5, and blocks HTTPS-to-HTTP downgrades and cross-host redirects. Outbound requests occur only for user-initiated actions:

| Feature / Trigger | Target hosts |
|---|---|
| Optional Cloud AI (`BYOK`) | `api.openai.com`, `api.anthropic.com`, `generativelanguage.googleapis.com` (`x-goog-api-key` header), `api.groq.com`, `openrouter.ai`, or user-configured HTTPS/loopback endpoint |
| Local AI endpoint | `127.0.0.1:11434`, `localhost:11434`, `localhost:5167` (loopback HTTP allowed) |
| Model and FFmpeg setup | `huggingface.co`, `github.com/mt-mograph/ffmpeg-lgpl`, `github.com/FFmpeg-Builds/FFmpeg-Builds` (and `api.nuget.org` at Windows build time for ONNX Runtime) |
| Calendar OAuth & sync | `accounts.google.com`, `oauth2.googleapis.com`, `openidconnect.googleapis.com`, `www.googleapis.com`, `login.microsoftonline.com`, `graph.microsoft.com` |
| App update checks | `github.com/shareefmx/Minomeet/releases/latest/download/latest.json`, `api.github.com` |
| Action-item webhooks | User-configured HTTPS webhook URL (only when explicitly triggered) |

## Recording consent and legal notice

> **Note:** Always inform call participants and obtain required consent before recording, transcribing, or translating any meeting. Laws governing two-party vs one-party recording consent vary by country and state. This documentation is technical guidance and **not legal advice**.

## Reporting security vulnerabilities

Do not report suspected security vulnerabilities in public GitHub issues, pull requests, or forum posts.

Follow [SECURITY.md](https://github.com/shareefmx/Minomeet/blob/main/SECURITY.md):

1. **Preferred:** Submit a private report via [GitHub Private Vulnerability Reporting](https://github.com/shareefmx/Minomeet/security/advisories/new).
2. **Direct contact:** Email `shareef@minomeet.in`.

Review [docs/SECURITY_AND_TRUST.md](https://github.com/shareefmx/Minomeet/blob/main/docs/SECURITY_AND_TRUST.md) and [minomeet.in/security](https://minomeet.in/security/) for OpenSSF Scorecard, OpenSSF Best Practices (`Gold`, project 17654), REUSE 3.3 compliance, fuzzing, and release signing details.
