<img src="https://avatars.githubusercontent.com/u/129898917?v=4" alt="cyborgai" width="160" height="160">

# app_peer_ai_beta Release Packager

This repository is a **release packaging workspace** for `app_peer_ai`.
It does not build the full application source tree by itself; it collects a built binary, prepares release artifacts, and publishes a GitHub release.

## What This Repository Does

- Collects the `app_peer_ai` binary already built for `x86_64-unknown-linux-musl`
- Creates release artifacts inside `output/`
- Creates (or updates) a GitHub release using the version in `config.toml`
- Uploads artifacts from `output/` to that release

> ## Colab Scope (Important)
>The Colab flow in this repository is **only for testing the Linux MUSL target**:
> - `x86_64-unknown-linux-musl`

Colab is used as a convenient validation environment for that single target.

### Colab Quick Test Link

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1zHkJLt40Jk4PVWxtUO94vl4jOAY7aQS9?usp=sharing)

Direct link: https://colab.research.google.com/drive/1zHkJLt40Jk4PVWxtUO94vl4jOAY7aQS9?usp=sharing

## Real Platform Support of app_peer_ai

`app_peer_ai` is not limited to Colab. The application can be built for multiple environments when the proper Rust toolchain/target is configured, including:

- Linux (`x86_64`, `aarch64`, and other supported targets)
- macOS (`x86_64`, `aarch64`)
- ARM64 boards (including Raspberry Pi families)
- Embedded-oriented Rust targets (when supported by your hardware/runtime constraints)

Note: Arduino-class MCUs have strict memory/runtime constraints; support depends on the exact board, target triple, and crate compatibility.

## Repository Layout

- `config.toml`: release metadata (`version`, title, etc.)
- `scripts_release/run_build_release_local.sh`: builds local release package in `output/`
- `scripts_release/run_github_release.sh`: tags and publishes GitHub release with artifacts
- `output/`: generated release files

## License

CC BY-NC-ND 4.0 Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International.
