# AI and models

Detailed reference for speech-to-text models, built-in neural models, external AI providers, credential storage, and local vs cloud boundaries.

## Table of contents

- [Speech-to-text model catalog](#speech-to-text-model-catalog)
- [Built-in local summary models](#built-in-local-summary-models)
- [AI summary and chat providers](#ai-summary-and-chat-providers)
- [API key storage](#api-key-storage)
- [What leaves the device and when](#what-leaves-the-device-and-when)

## Speech-to-text model catalog

Minomeet prioritizes on-device speech recognition via **Parakeet** (ONNX Runtime) and **Whisper** (`whisper-rs` GGML).

### Models listed in Settings -> Transcription (`MASTER_CATALOG`)

| Model ID | Engine | Listed size | Listed RAM | Notes |
|---|---|---|---|---|
| `parakeet-tdt-0.6b-v3-int8` | Parakeet (ONNX) | `650 MB` (`~670 MB` total artifacts) | `2 GB` | Default recommended real-time model; 25 European languages |
| `whisper-tiny` | Whisper (GGML) | `74 MB` | `500 MB` | Fast multilingual fallback |
| `whisper-tiny-q5_1` | Whisper (GGML) | `31 MB` | `300 MB` | Compact quantized model |
| `whisper-base` | Whisper (GGML) | `142 MB` | `1 GB` | Balanced lightweight model |
| `whisper-base-q5_1` | Whisper (GGML) | `57 MB` | `600 MB` | Quantized base model |
| `whisper-small-q5_1` | Whisper (GGML) | `181 MB` | `1.5 GB` | Improved quantized accuracy |
| `whisper-medium` | Whisper (GGML) | `1.5 GB` (`1463 MB` in Rust catalog) | `4 GB` | Higher-accuracy medium model |
| `whisper-large-v3-turbo-q5_0` | Whisper (GGML) | `547 MB` | `2.5 GB` | Quantized large-v3-turbo |
| `whisper-large-v3-turbo` | Whisper (GGML) | `1.5 GB` (`1549 MB` in Rust catalog) | `4 GB` | High-accuracy turbo model |

Additional entries defined in Rust `config.rs` (`WHISPER_MODEL_CATALOG`) and `parakeet_engine.rs`: `parakeet-tdt-0.6b-v2-int8` (`661 MB`), `whisper-small` (`466 MB`), `whisper-large-v3` (`2951 MB`), `whisper-medium-q5_0` (`514 MB`), and `whisper-large-v3-q5_0` (`1031 MB`).

Optional cloud speech providers defined in the `transcript_settings` database schema: `Deepgram`, `ElevenLabs`, `OpenAI`, and `Groq`.

### Model storage folders

- **Whisper GGML files:** `<AppData>/models/`
- **Parakeet ONNX files:** `<AppData>/models/parakeet/`
- **Built-in GGUF files:** `<AppData>/models/summary/`

## Built-in local summary models

Built-in Neural AI runs quantized GGUF models locally via the bundled `llama-helper` sidecar (`llama-cpp-2`, with `Metal` on macOS, `Vulkan` on Linux, and CPU-only on Windows due to upstream CMake build races):

| Model ID | Filename | Size | Context window | Selection role |
|---|---|---|---|---|
| `qwen3.5:2b` | `Qwen3.5-2B-Q4_K_M.gguf` | `1221` MiB | `32768` (`32k`) | Auto-recommended below `14 GB` system RAM |
| `qwen3.5:4b` | `Qwen3.5-4B-Q4_K_M.gguf` | `2614` MiB (`2.6 GB`) | `32768` (`32k`) | Default high-quality local model (`>= 14 GB` RAM) |
| `gemma3:4b` | `gemma-3-4b-it-Q4_K_M.gguf` | `2374` MiB | `32768` (`32k`) | Balanced alternative |
| `gemma3:1b` | `gemma-3-1b-it-Q8_0.gguf` | `1019` MiB | `32768` (`32k`) | Fast compact model |

## AI summary and chat providers

Eight providers are selectable in **Settings -> AI Model**:

| Provider ID | Label | Default endpoint | Execution scope |
|---|---|---|---|
| `builtin-ai` | Built-in Neural AI (Local) | Local `llama-helper` sidecar | On-device |
| `ollama` | Ollama (Local) | `http://127.0.0.1:11434` | Local / LAN |
| `openai` | OpenAI | `https://api.openai.com` | Cloud API (BYOK) |
| `anthropic` | Anthropic Claude | `https://api.anthropic.com` | Cloud API (BYOK) |
| `google` | Google Gemini | `https://generativelanguage.googleapis.com` | Cloud API (BYOK) |
| `groq` | Groq | `https://api.groq.com` | Cloud API (BYOK) |
| `openrouter` | OpenRouter | `https://openrouter.ai` | Cloud API (BYOK) |
| `custom` | Custom OpenAI-Compatible Server | `http://localhost:8000/v1` | User-configured endpoint |

Remote endpoints require `https://` (`http://` is restricted strictly to loopback `localhost`, `127.0.0.1`, and `::1`). SSRF guards block metadata and link-local hosts (`169.254.*`, `metadata.google.internal`, `0.0.0.0`, `fe80:`).

## API key storage

- Cloud AI API keys are stored natively via `summary/keychain.rs`:
  - **macOS:** OS Keychain via `/usr/bin/security -i` over stdin.
  - **Windows:** Windows Credential Manager (`keyring` `windows-native` backend; runtime verification Not verified).
  - **Linux:** Secret Service (`keyring` `sync-secret-service` backend; runtime verification Not verified).
- SQLite `settings` key columns are cleared when persisted cleanly, the UI only receives masked key status, and `stripApiKeysFromSettings` removes keys from `localStorage` and JSON backups.

## What leaves the device and when

| Workflow | Default local mode | External / Cloud selection |
|---|---|---|
| Audio recording and media import | 100% local on device (`ffmpeg` + `Parakeet` / `Whisper`) | Sends audio only for the active request if a remote STT provider is configured |
| MOM summaries, Enhance, Follow-up Email, Ask AI | 100% local (`builtin-ai` or local `ollama`) | Sends the required transcript/notes prompt text to your selected cloud provider |
| AI Interpreter (Beta) | Local Parakeet STT + configured AI translation + local OS TTS | Sends recognized segments to your selected provider only if configured to a cloud LLM |
| Model & FFmpeg downloads | N/A (requires network once) | Fetches verified artifacts from Hugging Face or GitHub Releases |
| Calendar sync | Direct PKCE OAuth with Google or Microsoft | Fetches read-only calendar windows directly from Google/Microsoft; **never** sent to AI providers or Minomeet servers |
| Action-item webhooks | Off by default | Sends only user-selected action items to a user-configured HTTPS webhook URL |
