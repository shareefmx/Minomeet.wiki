# Glossary

Technical terms used across Minomeet AI source code, Settings, and documentation.

| Term | Meaning in Minomeet AI |
|---|---|
| AES-256-GCM | Authenticated symmetric encryption (`aes-gcm` crate) used with 96-bit `OsRng` nonces and the `MMENC` v2 file format to encrypt saved Calendar OAuth tokens on disk |
| BYOK | Bring Your Own Key: configuring an external API key for OpenAI, Anthropic, Google Gemini, Groq, OpenRouter, or a custom OpenAI-compatible server |
| CPAL | Cross-Platform Audio Library (workspace-patched in `vendor/cpal/`) used for audio stream capture alongside platform-native backends |
| Cosign | Sigstore keyless cryptographic signing tool generating verifiable release bundles (`*.sigstore.json`) |
| DCO | Developer Certificate of Origin (`Signed-off-by: Name <email>` trailer on Git commits, enforced on pull requests by `dco.yml`) |
| GGUF | Quantized local LLM file format executed on device by the bundled `llama-helper` sidecar (`llama-cpp-2`) |
| Minisign | Lightweight signature scheme used by `tauri-plugin-updater` to verify desktop update archives against embedded public key `4A2116F4E71DB7E9` |
| MOM | Minutes of Meeting: structured summary document containing Executive Summary, Key Decisions, and Action Items |
| NLMS | Normalized Least Mean Squares adaptive filter used by AI Interpreter (Beta) echo protection to prevent translated playback from leaking back into the microphone |
| ONNX Runtime | Cross-platform ML inference runtime (`ort` crate) powering local Parakeet speech recognition |
| Parakeet | NVIDIA Parakeet TDT speech-to-text model (`parakeet-tdt-0.6b-v3-int8`) supporting real-time local transcription across 25 European languages |
| PKCE | Proof Key for Code Exchange (`S256`): OAuth 2.0 extension used with ephemeral loopback callbacks (`127.0.0.1` / `localhost`) for Google and Microsoft Calendar sign-in |
| REUSE | FSFE machine-readable copyright and licensing specification validated by `check-licensing.mjs` and `reuse lint` |
| SBOM | Software Bill of Materials attached to GitHub Releases in CycloneDX (`minomeet-sbom.cdx.json`) and SPDX (`minomeet-sbom.spdx.json`) formats |
| Sidecar | Native helper executable bundled alongside the main desktop binary via Tauri `externalBin` (`ffmpeg` and `llama-helper`) |
| STT | Speech-to-text transcription (`Parakeet`, `Whisper`, or optional external speech APIs) |
| Tauri v2 | Desktop framework wrapping the static Next.js frontend in an OS WebView with a typed JSON IPC bridge (`invoke`/`listen`) into Rust (`app_lib`) |
| VAD | Voice Activity Detection (`Silero VAD`) used with `SegmentCutter` pause/max-length rules to detect speech boundaries |
| Whisper | OpenAI Whisper GGML model family executed locally on device via `whisper-rs` |
