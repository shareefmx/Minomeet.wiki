# Development

Guide for building, testing, linting, bumping versions, releasing, and resolving documented build issues in Minomeet AI.

## Table of contents

- [Prerequisites](#prerequisites)
- [Clone and install](#clone-and-install)
- [Run and build commands](#run-and-build-commands)
- [Tests and coverage](#tests-and-coverage)
- [Project structure](#project-structure)
- [Environment variables](#environment-variables)
- [Code style and licensing](#code-style-and-licensing)
- [Branch and pull request workflow](#branch-and-pull-request-workflow)
- [Release process](#release-process)
- [Troubleshooting documented build issues](#troubleshooting-documented-build-issues)

## Prerequisites

| Dependency | Verified requirement / version | Notes |
|---|---|---|
| Git | Current CLI | Required for checkout and submodules |
| Node.js | `20` | Used in CI workflows |
| pnpm | `12.21.0` | Install globally via `npm install --global pnpm@12.21.0` |
| Bun | `1.4.4` (in CI) | Runs frontend test suites via `scripts/run-frontend-tests.mjs` |
| Rust | `>= 1.94` (`1.99.1` pinned in build workflows) | Edition `2021`; CI installs `rustfmt`, `clippy`, `llvm-tools-preview`, `cargo-llvm-cov` |
| macOS native tools | Xcode Command Line Tools | `CoreAudio`, `Metal`, `ScreenCaptureKit`; `LZMA_API_STATIC=1` required |
| Windows native tools | VS C++ Build Tools, Windows 10/11 SDK, WebView2 Runtime, CMake, LLVM/Clang | Optional Vulkan SDK (`1.4.309.0+`) for Whisper GPU; `llama-helper` builds CPU-only |
| Linux packages | `build-essential`, `pkg-config`, `cmake`, `clang`, `libclang-dev`, `libwebkit2gtk-4.1-dev`, `libappindicator3-dev`, `librsvg2-dev`, `patchelf`, `libssl-dev`, `libasound2-dev`, `libpulse-dev`, `libvulkan-dev`, `vulkan-tools`, `libsqlite3-dev`, `fuse`, `libfuse2` | Debian/Ubuntu Tauri v2 + audio + Vulkan prerequisites (`BUILD.md`) |

## Clone and install

```sh
git clone https://github.com/shareefmx/Minomeet.git
cd Minomeet/frontend
npm install --global pnpm@12.21.0
pnpm install --frozen-lockfile
```

## Run and build commands

### Frontend and Tauri desktop (`frontend/`)

All commands below exist in `frontend/package.json`:

| Command | Action |
|---|---|
| `pnpm tauri:dev` | Start Tauri desktop app with auto-detected GPU features (`scripts/tauri-auto.js dev`) |
| `pnpm tauri:dev:metal` / `:cpu` / `:cuda` / `:vulkan` | Start desktop dev build with an explicit acceleration feature |
| `pnpm dev` | Run standalone Next.js dev server on port `3118` |
| `pnpm build` | Generate `CHANGELOG` JSON (`prebuild`) and static Next.js export (`frontend/out`) |
| `pnpm tauri:build` | Build native desktop release bundle (`dmg`, `exe`/`msi`, or `deb`/`AppImage`) |
| `pnpm typecheck` | Run TypeScript check (`tsc --noEmit`) |
| `pnpm lint` | Run `next lint` |

### Rust backend (repository root)

```sh
# Fetch and verify LGPL ffmpeg sidecar if needed
node scripts/fetch-ffmpeg.mjs --target aarch64-apple-darwin

# Check llama-helper (macOS / Linux)
CMAKE_DISABLE_FIND_PACKAGE_OpenSSL=TRUE cargo check --locked -p llama-helper

# Format and Clippy
cargo fmt --check
cargo clippy --locked -p minomeet --all-targets
```

## Tests and coverage

| Target | Command | Reference baseline |
|---|---|---|
| Frontend unit & UI suite (`bun test`) | `cd frontend && pnpm test` | Uses batch isolation in `scripts/run-frontend-tests.mjs` |
| Frontend LCOV coverage | `cd frontend && pnpm test:coverage` | `91.10%` (`19,375 / 21,267` lines in `docs/QUALITY_REPORT.md`, 2026-12-13) |
| Rust unit tests | `cargo test --locked -p minomeet --lib` | Run at repository root |
| Rust integration & fuzz-boundary tests | `cargo test --locked -p minomeet --test build_idempotency --test security_fuzz --test upgrade_migration` | Tests FFmpeg idempotency, SQLite upgrades, and input boundaries |
| Rust LCOV coverage | `cargo llvm-cov --package minomeet --all-targets --lcov --output-path target/rust-lcov.info` | `75.94%` (`41,550 / 54,708` lines in `docs/QUALITY_REPORT.md`, 2026-12-13) |
| Combined Codecov baseline | Uploaded from `ci.yml` (`frontend` + `backend` flags) | `80.19%` documented in `docs/QUALITY_REPORT.md` (branch coverage not measured) |
| Docs & licensing checks | `node scripts/check-docs.mjs && node scripts/check-licensing.mjs` | Verified in CI (`ci.yml`, `reuse.yml`) |
| Release preflight check | `node scripts/verify-release.mjs --pre-release` | Validates version parity and changelog |

## Project structure

```text
Minomeet/
├── .github/workflows/       # CI, fuzzing, CodeQL, REUSE, DCO, Scorecard, Sonar, builds, release, activity tracker
├── design/                  # Logo and brand assets
├── docs/                    # Architecture, features, security, compliance reports, and Mermaid diagrams
├── frontend/
│   ├── public/              # Static assets and icons
│   ├── scripts/             # tauri-auto.js wrapper
│   ├── src/                 # Next.js routes, React UI screens, components, services, contexts, utils
│   ├── src-tauri/           # Rust crate (`minomeet` / `app_lib`), migrations/, templates/, binaries/, tauri.conf.json
│   └── tests/               # Frontend tests executed via Bun
├── llama-helper/            # Rust inference sidecar wrapping llama-cpp-2 (GGUF runtime)
├── scripts/                 # Build verification, FFmpeg downloader, version bumper, doc/license/release checks
├── tracking/                # Centralized lifecycle tracker scripts, JSON schemas, tests, and config
└── vendor/cpal/             # Workspace-patched CPAL audio capture dependency
```

## Environment variables

Defined in `.env.example`, `frontend/.env.example`, `frontend/src-tauri/.env.example`, and `build.rs` (store real values strictly in local untracked `.env` files, never in Git):

| Category | Variable names |
|---|---|
| Local dev / API | `PORT`, `NODE_ENV`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY` |
| Calendar OAuth build/runtime | `MINOMEET_GOOGLE_CLIENT_ID`, `MINOMEET_GOOGLE_CLIENT_SECRET`, `MINOMEET_MICROSOFT_CLIENT_ID`, `MINOMEET_MICROSOFT_TENANT_ID`, `MINOMEET_MICROSOFT_REDIRECT_NO_PORT` |
| Updater signing | `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` |
| Build & portability flags | `SKIP_FFMPEG_DOWNLOAD`, `LZMA_API_STATIC`, `CMAKE_DISABLE_FIND_PACKAGE_OpenSSL`, `SOURCE_DATE_EPOCH`, `NEXT_TELEMETRY_DISABLED` |
| Sidecar & debugging | `MINOMEET_LLAMA_HELPER`, `LLAMA_IDLE_TIMEOUT`, `MINOMEET_DEBUG_LOG`, `MINOMEET_DOODLE_URL` |

`frontend/src-tauri/build.rs` emits OAuth settings into `OUT_DIR/oauth_config.rs` without `cargo:rustc-env` so secret values are kept out of compiler logs.

## Code style and licensing

- All commits on pull requests must include a DCO sign-off trailer (`git commit -s`), verified by `.github/workflows/dco.yml`.
- Every project-owned source/config file must carry inline `SPDX-FileCopyrightText` and `SPDX-License-Identifier` headers (or matching entry in `REUSE.toml`), enforced by `node scripts/check-licensing.mjs` and `reuse lint`.

## Branch and pull request workflow

The `main` branch enforces an active repository ruleset requiring passing checks before merge: `Frontend Typecheck, Lint & Tests`, `Rust Formatting, Clippy & Security/Unit Tests`, `Portability & Release Verification Scripts`, `SPDX & REUSE License Check`, `Verify Developer Certificate of Origin`, `Gitleaks Secret Scan`, `Cargo Audit & pnpm Audit`, and `CodeQL` (`javascript-typescript`, `rust`, `actions`). Open all changes via DCO-signed pull requests.

## Release process

1. Atomically bump versions across `tauri.conf.json`, `frontend/package.json`, and `frontend/src-tauri/Cargo.toml`:

   ```sh
   node scripts/bump-version.mjs 0.1.35
   ```

2. Update `CHANGELOG.md` with a matching `## [0.1.35]` heading and run `node scripts/verify-release.mjs --pre-release`.
3. Merge via pull request, create and push the SemVer Git tag (`v0.1.35`), and let `.github/workflows/release.yml` run credential preflight (`check-updater-signing-key.py`, `check-google-desktop-client.py`), build all 4 supported targets, generate `SHA256SUMS.txt`, SPDX/CycloneDX SBOMs, Cosign bundle, provenance attestation, and Minisign `latest.json`.

## Troubleshooting documented build issues

| Issue | Root cause & documented fix |
|---|---|
| FFmpeg rebuild loop on every `cargo` invocation | `build.rs` and `build/ffmpeg.rs` no longer emit `cargo:rerun-if-changed=binaries`; `ensure_ffmpeg_binary_with_spec` uses an idempotent SHA-256 fast path without touching binary mtime/ctime. Verified via `tests/build_idempotency.rs`. |
| Updater key verification error (`4A2116F4E71DB7E9`) | `v0.1.31` rotated the Minisign public key. CI runs `scripts/check-updater-signing-key.py` to confirm `TAURI_SIGNING_PRIVATE_KEY` derives the embedded pubkey; users on `<= 0.1.30` must manually install `v0.1.31+` once. |
| Homebrew `liblzma.5.dylib` launch crash (`v0.1.25`) | Dynamic linking to `/opt/homebrew/opt/xz/lib/liblzma.5.dylib` crashed Macs without matching Homebrew libraries. Fixed in `v0.1.26` via static `xz2`/`zip`, `LZMA_API_STATIC=1`, clearing `PKG_CONFIG_PATH`/`LIBRARY_PATH`, and enforcing `scripts/check-dylibs.sh`. Set `CMAKE_DISABLE_FIND_PACKAGE_OpenSSL=TRUE` for `llama-helper` to avoid Homebrew OpenSSL `X509_NAME` macro conflicts. |
| Missing Google or Microsoft sign-in client IDs | Without `MINOMEET_GOOGLE_CLIENT_ID` / `MINOMEET_MICROSOFT_CLIENT_ID`, debug builds prompt you to configure `.env` and release builds report sign-in unconfigured. `release.yml` preflight fails closed if client IDs or `MINOMEET_GOOGLE_CLIENT_SECRET` are absent, and `ci.yml` tests PKCE behavior via `scripts/check-google-desktop-client.py --self-test`. |
