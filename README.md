# deploko-cli

[![crates.io](https://img.shields.io/crates/v/deploko-cli.svg)](https://crates.io/crates/deploko-cli)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![CI](https://github.com/deploko/deploko-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/deploko/deploko-cli/actions)

The CLI for [Deploko](https://deploko.dev) — declarative full-stack deployment from a single `deploko.toml`.

---

## Install

```bash
# via cargo
cargo install deploko-cli

# via install script (Linux / macOS)
curl -fsSL https://deploko.dev/install | sh

# via Homebrew (macOS / Linux)
brew install deploko/tap/deploko

# via Scoop (Windows)
scoop bucket add deploko https://github.com/deploko/scoop-deploko
scoop install deploko
```

Prebuilt binaries for all platforms are on the [releases page](https://github.com/deploko/deploko-cli/releases).

---

## Quick Start

```bash
# Authenticate
deploko auth login

# Scaffold a deploko.toml
deploko init

# Preview what will be provisioned
deploko plan

# Provision everything
deploko up

# Check status
deploko status
```

---

## Commands

| Command | Description |
|---------|-------------|
| `deploko init` | Detect stack, scaffold `deploko.toml` |
| `deploko validate` | Parse and validate `deploko.toml`, exit 1 on error |
| `deploko plan` | Dry-run — show what will change |
| `deploko up` | Provision or update stack |
| `deploko down --confirm` | Tear down stack |
| `deploko logs [service]` | Tail logs from any service |
| `deploko status` | Show service health and endpoints |
| `deploko promote <from> <to>` | Promote environment (e.g. staging → production) |
| `deploko backup now` | Trigger manual backup |
| `deploko backup list` | List available backups |
| `deploko restore <id> --confirm` | Restore from backup |
| `deploko env set KEY VALUE` | Set a secret |
| `deploko env unset KEY` | Remove a secret |
| `deploko env list` | List secret key names |
| `deploko auth login` | Authenticate via browser |
| `deploko auth logout` | Remove stored token |
| `deploko auth whoami` | Print current user info |

Full reference: [docs.deploko.dev/cli](https://docs.deploko.dev/cli)

---

## Global Flags

| Flag | Description |
|------|-------------|
| `--no-color` | Disable colored output |
| `--output json` | Machine-readable JSON output |
| `--quiet` | Suppress progress output |
| `--verbose` | Enable debug logging |
| `--spec <path>` | Override default `deploko.toml` path |

---

## Configuration

Token and defaults are stored in `~/.config/deploko/config.toml`.

```toml
# ~/.config/deploko/config.toml
api_token = "dp_..."
default_region = "ap-southeast-1"
```

Environment variable overrides:

| Variable | Description |
|---|---|
| `DEPLOKO_API_TOKEN` | API token (overrides config file) |
| `DEPLOKO_API_URL` | API base URL (for self-hosting) |
| `DEPLOKO_LOG` | Log filter (e.g. `debug`, `deploko=trace`) |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Spec parse or validation error |
| `2` | API error (auth, server, network) |
| `3` | User abort (missing `--confirm`) |

---

## MSRV

Minimum Supported Rust Version: **1.70**

## License

Apache License 2.0 — see [LICENSE](LICENSE).
