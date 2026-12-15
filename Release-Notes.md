# Release notes

Minomeet AI release history is maintained in [CHANGELOG.md](https://github.com/shareefmx/Minomeet/blob/main/CHANGELOG.md) and published with installers, checksums, SBOMs, and Sigstore provenance on [GitHub Releases](https://github.com/shareefmx/Minomeet/releases).

## Latest release summary: v0.1.34 (2026-12-15)

- **Live transcript improvements:** Displays timestamped partial-word previews at audio time during live recording, replaces each preview cleanly with its finalized sentence, prevents out-of-order partial updates from overwriting newer text, and flushes pending segments on recording stop.
- **Inference threading:** Runs Whisper and Parakeet decoding on Tokio's blocking pool with bounded queues so heavy speech inference does not stall UI or async tasks.
- **Google Calendar PKCE:** Passes the matching Google Desktop client secret during token exchange and refresh alongside PKCE and state validation.
- **Sidecar updates:** Updated pinned LGPL FFmpeg `8.1.4` builds for Windows and Linux.

## Recent releases

| Version | Date | Key highlights | Links |
|---|---|---|---|
| `v0.1.34` | `2026-12-15` (tag `2026-12-14`) | Live partial/final transcript fixes, blocking inference pool, Google Desktop PKCE secret fix, FFmpeg 8.1.4 | [Tag v0.1.34](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.34) |
| `v0.1.33` | `2026-12-13` | OpenSSF Best Practices Gold readiness, live preview stability fixes, verification documentation updates | [Tag v0.1.33](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.33) |
| `v0.1.32` | `2026-12-12` | Google Desktop OAuth preflight enforcement across release builds | [Tag v0.1.32](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.32) |
| `v0.1.31` | `2026-12-11` | OpenSSF Silver reporting, pre-migration SQLite `.bak` snapshots, Minisign updater key rotation (`4A2116F4E71DB7E9`), CLI installers | [Tag v0.1.31](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.31) |
| `v0.1.30` | `2026-12-03` | Linux x64 `.deb` & `.AppImage` installers and signed AppImage updater support | [Tag v0.1.30](https://github.com/shareefmx/Minomeet/releases/tag/v0.1.30) |

For versions `v0.1.0` through `v0.1.29`, see the full changelog in [CHANGELOG.md](https://github.com/shareefmx/Minomeet/blob/main/CHANGELOG.md) and the release archive on [GitHub Releases](https://github.com/shareefmx/Minomeet/releases).
