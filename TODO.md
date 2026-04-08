# deploko-cli — TODO

CLI binary crate for Deploko. Depends on `deploko-spec` for parsing and validation.

**SemVer target:** `v0.2.0` first stable binary release
**MSRV:** 1.70
**Commit convention:** [Conventional Commits](https://www.conventionalcommits.org)

---

## Phase 0 — Crate Bootstrap
**Milestone:** `v0.2.0-alpha`

### 0.1 Cargo Setup
- [ ] Create `Cargo.toml`
  - [ ] Inherit `[package]` fields from workspace
  - [ ] Set `name = "deploko-cli"`
  - [ ] Set `description = "CLI for the Deploko full-stack deployment platform"`
  - [ ] Set `keywords = ["deployment", "cli", "paas", "infrastructure"]`
  - [ ] Set `categories = ["command-line-utilities", "development-tools"]`
  - [ ] Add `[[bin]]`: `name = "deploko"`, `path = "src/main.rs"`
  - [ ] Dependencies: `deploko-spec` (path), `clap`, `tokio`, `reqwest`, `serde_json`, `anyhow`, `tracing`, `tracing-subscriber`
  - [ ] Dev-dependencies: `wiremock`, `assert_cmd`, `predicates`, `insta`, `tempfile`

### 0.2 Repo Files
- [ ] Create `README.md` ✅
- [ ] Create `LICENSE` (Apache-2.0)
- [ ] Create `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com) format)
- [ ] Create `.gitignore` (`/target`, `**/*.rs.bk`, `.env`)

### 0.3 CI
- [ ] Create `.github/workflows/ci.yml`
  - [ ] Job `fmt`: `cargo fmt --all --check`
  - [ ] Job `clippy`: `cargo clippy --all-targets --all-features -- -D warnings`
  - [ ] Job `test`: matrix `[ubuntu-latest, macos-latest, windows-latest]` × `[stable, 1.70]`
    - [ ] Steps: checkout → install toolchain → cache → `cargo test --all-features`
  - [ ] Job `deny`: `cargo deny check`
  - [ ] Job `msrv`: install `1.70` → `cargo check`
  - [ ] Concurrency group: cancel stale runs

- [ ] Create `.github/workflows/release.yml`
  - [ ] Trigger: push tags `v[0-9]+.[0-9]+.[0-9]+*`
  - [ ] Job `validate-tag`: verify tag matches `Cargo.toml`; verify `CHANGELOG.md` entry
  - [ ] Job `build-binaries` (`needs: validate-tag`):
    - [ ] Matrix targets:
      - [ ] `x86_64-unknown-linux-gnu` (`ubuntu-latest`)
      - [ ] `aarch64-unknown-linux-gnu` (`ubuntu-latest`, via `cross`)
      - [ ] `x86_64-apple-darwin` (`macos-latest`)
      - [ ] `aarch64-apple-darwin` (`macos-latest`)
      - [ ] `x86_64-pc-windows-msvc` (`windows-latest`)
    - [ ] Steps per target: checkout → install toolchain + target → build release → strip (Linux/macOS) → archive → SHA256 → upload artifact
  - [ ] Job `generate-sbom` (`needs: validate-tag`): `cargo cyclonedx` → upload artifact
  - [ ] Job `sign-binaries` (`needs: build-binaries`): `cosign` keyless sign each archive → upload `.sig`
  - [ ] Job `publish` (`needs: validate-tag`): `cargo publish -p deploko-cli`
  - [ ] Job `create-release` (`needs: [publish, build-binaries, generate-sbom, sign-binaries]`):
    - [ ] Generate `SHA256SUMS`
    - [ ] Extract CHANGELOG entry for version
    - [ ] Create GitHub Release with: all archives, `.sig` files, SBOM, `SHA256SUMS`

- [ ] Create `.github/workflows/security.yml`
  - [ ] Weekly cron + `workflow_dispatch`
  - [ ] `cargo audit --json`; on failure open GitHub issue
  - [ ] `cargo deny check advisories`; on failure open GitHub issue

- [ ] Create `.github/dependabot.yml`
  - [ ] Cargo: weekly, Monday, max 5 PRs, label `dependencies`
  - [ ] GitHub Actions: monthly, label `ci`

### 0.4 DevSecOps
- [ ] Enable secret scanning on repo
- [ ] Enable push protection
- [ ] Enable Dependabot security updates
- [ ] Enable private vulnerability reporting
- [ ] Branch protection `main`: require PR, require CI pass, require signed commits, no force push
- [ ] Branch protection `develop`: require PR, require CI pass
- [ ] Install DCO app, set as required status check on `main`
- [ ] Pin all GitHub Actions to full commit SHA
- [ ] Add `permissions: read-all` default; scope `contents: write` to release job, `id-token: write` to signing job

---

## Phase 1 — CLI Structure
**Milestone:** `v0.2.0`

### 1.1 Entry Point (`src/main.rs`)
- [ ] Initialize `tracing_subscriber` with `DEPLOKO_LOG` env var filter
- [ ] Parse CLI args with Clap
- [ ] Run `tokio::main` async runtime
- [ ] Map all errors to exit codes: 0 / 1 / 2 / 3
- [ ] Never print raw Rust backtraces to user — catch all errors, format cleanly

### 1.2 Root Command (`src/cli.rs`)
- [ ] Define `Cli` struct with `#[derive(Parser)]`
  - [ ] Global `--no-color: bool`
  - [ ] Global `--output: OutputFormat` (enum: `Human`, `Json`)
  - [ ] Global `--quiet: bool`
  - [ ] Global `--verbose: bool`
  - [ ] Global `--spec: Option<PathBuf>`
  - [ ] Subcommand `command: Commands`
- [ ] Define `Commands` enum: `Init`, `Validate`, `Plan`, `Up`, `Down`, `Logs`, `Status`, `Promote`, `Backup`, `Restore`, `Env`, `Auth`

### 1.3 Config (`src/config.rs`)
- [ ] Define `CliConfig`: `api_token: Option<String>`, `default_region: Option<Region>`, `api_base_url: String`
- [ ] `fn load() -> Result<CliConfig>`
  - [ ] Read `~/.config/deploko/config.toml` via XDG
  - [ ] Override `api_token` from `DEPLOKO_API_TOKEN` env var
  - [ ] Override `api_base_url` from `DEPLOKO_API_URL` env var
  - [ ] Return defaults if file missing (not an error)
- [ ] `fn save(config: &CliConfig) -> Result<()>`
  - [ ] Create `~/.config/deploko/` if absent
  - [ ] Write via `toml::to_string`
  - [ ] Set file permissions `0o600` on Unix

---

## Phase 2 — Commands

### 2.1 `deploko init` (`src/commands/init.rs`)
- [ ] Detect `package.json` → read `dependencies` to infer framework:
  - [ ] `"next"` → `Nextjs`
  - [ ] `"@sveltejs/kit"` → `Sveltekit`
  - [ ] `"astro"` → `Astro`
  - [ ] `"nuxt"` or `"nuxt3"` → `Nuxt`
  - [ ] `"remix"` → `Remix`
  - [ ] Has `package.json`, no match → `Vite`
- [ ] Detect `Cargo.toml` → `Rust`
- [ ] Detect `pyproject.toml` or `requirements.txt` → `Python`
- [ ] Detect `go.mod` → `Go`
- [ ] Detect `Dockerfile` only → `Docker`
- [ ] Prompt: project name (validate inline: 3–63 chars, `[a-z0-9-]+`)
- [ ] Prompt: confirm detected framework/runtime (show `[y/N]`, allow override)
- [ ] Prompt: region (list with `*ap-southeast-1 (recommended)`)
- [ ] Prompt: enable database? `[y/N]`
  - [ ] If yes: prompt engine (default `postgres`) and version (default `16`)
- [ ] Prompt: enable auth? `[y/N]` (only if database enabled)
  - [ ] If yes: prompt providers (multi-select)
- [ ] Prompt: enable storage? `[y/N]`
- [ ] Write `deploko.toml` from answers
- [ ] Abort if `deploko.toml` already exists and `--force` not set
- [ ] Print: `✓ Created deploko.toml — run 'deploko plan' to preview`

### 2.2 `deploko validate` (`src/commands/validate.rs`)
- [ ] Locate spec: `--spec` flag or `parse_auto(cwd)`
- [ ] Parse — print `ParseError` details and exit 1 on failure
- [ ] Run `validate(&spec)` → `ValidationReport`
- [ ] Valid: print `✓ deploko.toml is valid`, print warnings with `⚠`, exit 0
- [ ] Invalid: print each error as `✗ [field] message — fix hint`, print warnings, exit 1
- [ ] `--output json`: `{ "valid": bool, "errors": [...], "warnings": [...] }`

### 2.3 `deploko plan` (`src/commands/plan.rs`)
- [ ] Run validate — exit 1 if invalid
- [ ] Compile spec to `CompiledSpec`
- [ ] Verify API token present — print auth hint if missing, exit 2
- [ ] `POST /v1/plan` with `CompiledSpec`
- [ ] Print each `ResourceChange`:
  - [ ] `+` green (create), `~` yellow (update), `-` red (destroy), `=` dim (no-op)
- [ ] Print: `Plan: N to create, M to update, P to destroy`
- [ ] Exit 0 on success, exit 2 on API error

### 2.4 `deploko up` (`src/commands/up.rs`)
- [ ] Run validate — exit 1 if invalid
- [ ] Compile spec
- [ ] `POST /v1/deployments`
- [ ] Poll `GET /v1/deployments/{id}` every 3s
- [ ] Print progress per service state change: `→ Provisioning...` / `✓ Ready (Xs)`
- [ ] On completion: print endpoint table (service | URL | status)
- [ ] On failure: print failed service + error, exit 2
- [ ] Ctrl+C: print `Deployment continuing in background. Run 'deploko status' to check.`

### 2.5 `deploko down` (`src/commands/down.rs`)
- [ ] Without `--confirm`: print warning + exit 3 (no API call)
- [ ] With `--confirm`: `DELETE /v1/deployments/{project}` → poll → print `✓ Stack destroyed`

### 2.6 `deploko logs` (`src/commands/logs.rs`)
- [ ] Optional positional arg `[service]` (frontend/backend/database/all, default: all)
- [ ] Flag `--follow` / `-f`
- [ ] Flag `--since <duration>` (default: `10m`)
- [ ] Flag `--lines <n>` (default: `100`)
- [ ] Connect to log stream endpoint (SSE)
- [ ] Print: `[HH:MM:SS] [service] message`
- [ ] Ctrl+C: clean disconnect, exit 0

### 2.7 `deploko status` (`src/commands/status.rs`)
- [ ] `GET /v1/projects/{name}/status`
- [ ] Print table: `SERVICE | STATUS | UPTIME | ENDPOINT`
- [ ] Color: healthy=green, degraded=yellow, down=red
- [ ] `--output json`: raw API response

### 2.8 `deploko promote` (`src/commands/promote.rs`)
- [ ] Required args: `<from>` `<to>`
- [ ] Validate both env names in `deploko.toml`
- [ ] Flag `--no-snapshot` (skip DB snapshot, default: snapshot taken)
- [ ] `POST /v1/projects/{name}/promote` → poll → print `✓ Promoted {from} → {to}`

### 2.9 `deploko backup` (`src/commands/backup.rs`)
- [ ] Subcommand `now`: `POST /v1/projects/{name}/backups` → poll → print ID + size
- [ ] Subcommand `list`: `GET /v1/projects/{name}/backups` → table: ID | TIMESTAMP | SIZE | TYPE

### 2.10 `deploko restore` (`src/commands/restore.rs`)
- [ ] Required arg: `<backup-id>`
- [ ] Without `--confirm`: print affected services + exit 3
- [ ] With `--confirm`: `POST /v1/projects/{name}/restore` → poll → print `✓ Restored from backup {id}`

### 2.11 `deploko env` (`src/commands/env.rs`)
- [ ] Subcommand `set <KEY> <VALUE>`:
  - [ ] Validate KEY matches `^[A-Z][A-Z0-9_]*$` client-side
  - [ ] `PUT /v1/projects/{name}/secrets/{key}`
  - [ ] Print `✓ Secret set: {KEY}` — never echo value
- [ ] Subcommand `unset <KEY>`: `DELETE /v1/projects/{name}/secrets/{key}`
- [ ] Subcommand `list`: `GET /v1/projects/{name}/secrets` → print sorted key names

### 2.12 `deploko auth` (`src/commands/auth.rs`)
- [ ] Subcommand `login`:
  - [ ] Generate 32-byte random `state` nonce (hex-encoded)
  - [ ] Open browser to `https://deploko.dev/cli-auth?state={nonce}`
  - [ ] Start local HTTP server on `localhost:9876`
  - [ ] On callback: validate `state`, extract `token`, stop server
  - [ ] Save token to `CliConfig`, write `config.toml` with `0o600` permissions
  - [ ] Print `✓ Logged in. Token saved to ~/.config/deploko/config.toml`
- [ ] Subcommand `logout`:
  - [ ] Remove token from `CliConfig`, write config
  - [ ] Print `✓ Logged out`
- [ ] Subcommand `whoami`:
  - [ ] `GET /v1/me` → print email + plan name + project count

---

## Phase 3 — API Client (`src/api/`)

### 3.1 `ApiClient` (`src/api/client.rs`)
- [ ] Define `ApiClient { base_url, token, inner: reqwest::Client }`
- [ ] Constructor: build `reqwest::Client` with:
  - [ ] `User-Agent: deploko-cli/{version}`
  - [ ] Default `Accept: application/json`
  - [ ] Default `Authorization: Bearer {token}`
  - [ ] 30s connection timeout, 120s read timeout
  - [ ] TLS via rustls (no OpenSSL)
- [ ] `async fn request_with_retry(method, path, body)`:
  - [ ] Up to 3 retries with backoff 1s / 2s / 4s
  - [ ] Retry on HTTP 429 and 5xx only
  - [ ] Honor `Retry-After` header on 429

### 3.2 `ApiError` (`src/api/error.rs`)
- [ ] `Unauthorized` (401)
- [ ] `Forbidden` (403)
- [ ] `NotFound { resource: String }` (404)
- [ ] `Conflict { message: String }` (409)
- [ ] `UnprocessableEntity { errors: Vec<String> }` (422)
- [ ] `RateLimited { retry_after_secs: u64 }` (429)
- [ ] `ServerError { status: u16, message: String }` (5xx)
- [ ] `NetworkError(reqwest::Error)`
- [ ] `DeserializeError { body: String, source: serde_json::Error }`

### 3.3 API Methods (`src/api/client.rs`)
- [ ] `post_plan(spec: &CompiledSpec) -> Result<PlanResult, ApiError>`
- [ ] `post_deployment(spec: &CompiledSpec) -> Result<Deployment, ApiError>`
- [ ] `get_deployment(id: &str) -> Result<Deployment, ApiError>`
- [ ] `delete_deployment(project: &str) -> Result<(), ApiError>`
- [ ] `stream_logs(project: &str, params: LogParams) -> Result<impl Stream<...>, ApiError>`
- [ ] `get_status(project: &str) -> Result<ProjectStatus, ApiError>`
- [ ] `post_promote(project: &str, req: PromoteRequest) -> Result<Promotion, ApiError>`
- [ ] `post_backup(project: &str) -> Result<Backup, ApiError>`
- [ ] `list_backups(project: &str) -> Result<Vec<Backup>, ApiError>`
- [ ] `post_restore(project: &str, backup_id: &str) -> Result<Restore, ApiError>`
- [ ] `put_secret(project: &str, key: &str, value: &str) -> Result<(), ApiError>`
- [ ] `delete_secret(project: &str, key: &str) -> Result<(), ApiError>`
- [ ] `list_secrets(project: &str) -> Result<Vec<String>, ApiError>`
- [ ] `get_me() -> Result<User, ApiError>`

---

## Phase 4 — Testing

### 4.1 Unit Tests
- [ ] `Cli` parses `deploko validate --output json` correctly
- [ ] `Cli` parses `deploko logs backend --follow --since 1h`
- [ ] `Cli` parses `deploko down --confirm`
- [ ] `CliConfig::load()` reads `DEPLOKO_API_TOKEN` env var
- [ ] `CliConfig::load()` returns defaults when file missing
- [ ] `CliConfig::save()` creates directory if not exists
- [ ] `CliConfig::save()` sets `0o600` on Unix

### 4.2 Integration Tests (mock API via `wiremock`)
- [ ] `deploko validate` valid fixture → exit 0, zero API calls
- [ ] `deploko validate` invalid fixture → exit 1, prints error details
- [ ] `deploko plan` → calls `POST /v1/plan`, prints change summary
- [ ] `deploko up` → calls `POST /v1/deployments`, polls, prints endpoints
- [ ] `deploko up` 401 response → prints auth error, exit 2
- [ ] `deploko up` 422 response → prints field errors, exit 2
- [ ] `deploko down` without `--confirm` → exit 3, no API call
- [ ] `deploko down --confirm` → calls `DELETE /v1/deployments/{project}`
- [ ] `deploko env set DB_URL value` → calls `PUT .../secrets/DB_URL`
- [ ] `deploko env list` → calls `GET .../secrets`, prints key names, not values
- [ ] `deploko backup now` → calls `POST .../backups`
- [ ] `deploko restore <id>` without `--confirm` → exit 3

### 4.3 Output Snapshot Tests
- [ ] Snapshot: `deploko --help`
- [ ] Snapshot: `deploko validate --help`
- [ ] Snapshot: `deploko plan` output with mock plan result (create + update + no-op)
- [ ] Snapshot: `deploko status` output with healthy/degraded/down services

---

## Phase 5 — Distribution

### 5.1 Cross-Compilation
- [ ] Add `.cargo/config.toml` with linker settings per target
- [ ] Add `Cross.toml` for `cross` config
- [ ] Verify all 5 targets build: `x86_64-linux`, `aarch64-linux`, `x86_64-darwin`, `aarch64-darwin`, `x86_64-windows`
- [ ] Test each binary: `deploko --version` runs without error

### 5.2 Install Script (`scripts/install.sh`)
- [ ] Detect OS (`uname -s`) and arch (`uname -m`)
- [ ] Fetch latest release tag from GitHub API
- [ ] Construct download URL for the correct target
- [ ] Download archive to temp dir
- [ ] Verify SHA256 against `SHA256SUMS`
- [ ] Verify cosign signature against `.sig` file
- [ ] Extract binary
- [ ] Install to `/usr/local/bin/deploko` or `~/.local/bin/deploko`
- [ ] Verify: `deploko --version` prints correctly
- [ ] Print: `✓ Deploko vX.Y.Z installed`

### 5.3 Homebrew Formula
- [ ] Create `Formula/deploko.rb` in `deploko/homebrew-tap`
  - [ ] Set `url`, `sha256`, `version`
  - [ ] `test` block: `system "#{bin}/deploko", "--version"`
- [ ] Test: `brew install --build-from-source Formula/deploko.rb`

### 5.4 Scoop Manifest
- [ ] Create `bucket/deploko.json` in `deploko/scoop-deploko`
  - [ ] Set `url`, `hash`, `version`, `bin = "deploko.exe"`

### 5.5 Publish `v0.2.0`
- [ ] `cargo publish --dry-run -p deploko-cli` — zero errors
- [ ] Update `CHANGELOG.md` for `v0.2.0`
- [ ] Bump version to `0.2.0`
- [ ] Commit: `chore(release): v0.2.0`
- [ ] Annotated tag: `git tag -a v0.2.0 -m "Release v0.2.0"`
- [ ] Push tag → verify release workflow completes
- [ ] Verify all 5 binary targets in GitHub Release
- [ ] Verify `SHA256SUMS` correct
- [ ] Verify `.sig` files present
- [ ] Verify SBOM attached
- [ ] Test install script on clean Ubuntu 24.04 and macOS 14

---

## Ongoing

### SemVer Release Checklist
- [ ] All CI jobs green
- [ ] `cargo test --all-features` passes locally
- [ ] `cargo clippy -- -D warnings` clean
- [ ] `cargo fmt --check` clean
- [ ] `cargo deny check` passes
- [ ] `cargo audit` clean
- [ ] `CHANGELOG.md` updated
- [ ] Version bumped
- [ ] Annotated tag pushed → release workflow runs
- [ ] All binary targets in Release
- [ ] SBOM and `.sig` files attached

### Dependency Management (weekly)
- [ ] Review `cargo audit` output
- [ ] Review Dependabot PRs
- [ ] `cargo deny check` passes after merges

### Icebox
- [ ] Shell completions: `deploko completions <bash|zsh|fish>`
- [ ] Man page: `deploko.1`
- [ ] `deploko doctor` — diagnose config and connectivity issues
- [ ] `deploko pull` — reverse-scaffold `deploko.toml` from running stack
