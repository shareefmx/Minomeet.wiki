# Contributing

Guidelines for contributing code, documentation, bug reports, and security fixes to Minomeet AI.

## Before you start

- Read [CONTRIBUTING.md](https://github.com/shareefmx/Minomeet/blob/main/CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](https://github.com/shareefmx/Minomeet/blob/main/CODE_OF_CONDUCT.md) in the main repository.
- Follow the workspace setup and test verification steps in [Development](Development).

## Pull request checklist

1. Fork the repository and create a topic branch from `main`.
2. Sign every commit using Developer Certificate of Origin sign-off (`git commit -s`). Pull requests without valid `Signed-off-by: Name <email>` trailers fail the required `DCO Check` workflow.
3. Ensure every new or modified source file carries valid `SPDX-FileCopyrightText` and `SPDX-License-Identifier` headers (or annotation in `REUSE.toml`) and passes `node scripts/check-licensing.mjs`.
4. Run `node scripts/check-docs.mjs` if touching Markdown documentation (`README.md` or `docs/`). Never embed local machine home paths or credentials.
5. Run relevant checks before opening a PR:

```sh
# Frontend checks (inside frontend/)
pnpm typecheck && pnpm lint && pnpm test

# Rust checks (at repository root)
cargo fmt --check && cargo clippy --locked -p minomeet --all-targets && cargo test --locked -p minomeet --lib
```

## Ways to contribute

- **Bugs and documentation gaps:** Open an issue using the [issue chooser](https://github.com/shareefmx/Minomeet/issues/new/choose).
- **Security vulnerabilities:** Report privately through [Security Advisories](https://github.com/shareefmx/Minomeet/security/advisories/new) or email `shareef@minomeet.in`.
- **Support open-source infrastructure and code signing:** See [GitHub Sponsors](https://github.com/sponsors/shareefmx) and [Buy Me a Coffee](https://buymeacoffee.com/shareefmx).
