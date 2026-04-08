# deploko-cli — Architecture

Internal architecture of the `deploko-cli` crate. For the system-level architecture see the [deploko org hub](https://github.com/deploko/deploko/blob/main/ARCHITECTURE.md).

---

## Module Structure

```
deploko-cli/
└── src/
    ├── main.rs              — entry point, runtime init, error → exit code mapping
    ├── cli.rs               — Clap root command and Commands enum
    ├── config.rs            — CliConfig: load/save ~/.config/deploko/config.toml
    ├── commands/
    │   ├── mod.rs
    │   ├── init.rs          — stack detection, deploko.toml scaffolding
    │   ├── validate.rs      — parse + validate, human/JSON output
    │   ├── plan.rs          — compile + POST /v1/plan, diff output
    │   ├── up.rs            — POST /v1/deployments, polling, progress output
    │   ├── down.rs          — DELETE /v1/deployments, --confirm guard
    │   ├── logs.rs          — SSE log stream, --follow, --since
    │   ├── status.rs        — GET /v1/projects/{name}/status, table output
    │   ├── promote.rs       — POST /v1/projects/{name}/promote
    │   ├── backup.rs        — backup now / backup list subcommands
    │   ├── restore.rs       — POST /v1/projects/{name}/restore, --confirm guard
    │   ├── env.rs           — env set / env unset / env list subcommands
    │   └── auth.rs          — auth login / auth logout / auth whoami
    └── api/
        ├── mod.rs
        ├── client.rs        — ApiClient, request_with_retry
        ├── error.rs         — ApiError enum
        └── types.rs         — response structs (PlanResult, Deployment, Backup, etc.)
```

---

## Data Flow

```
User runs: deploko <command> [args]
        │
        ▼
   main.rs
   initialize tracing (DEPLOKO_LOG env var)
   parse args → cli.rs (Clap)
        │
        ├── load CliConfig
        │     ~/.config/deploko/config.toml
        │     + DEPLOKO_API_TOKEN env var override
        │     + DEPLOKO_API_URL env var override
        │
        ▼
   dispatch to commands/<command>.rs
        │
        ├── (if spec needed)
        │   deploko_spec::parse_toml()  ← reads deploko.toml
        │   deploko_spec::validate()    ← ValidationReport
        │   deploko_spec::compile()     ← CompiledSpec
        │
        ├── (if API needed)
        │   api/client.rs::ApiClient
        │   request_with_retry()        ← HTTPS + Bearer token
        │   → Provisioner API
        │
        ▼
   format output
        │
        ├── --output human  → colored terminal output
        └── --output json   → raw JSON to stdout
        │
        ▼
   exit with code: 0 / 1 / 2 / 3
```

---

## Exit Code Contract

| Code | Meaning | Triggered by |
|------|---------|--------------|
| `0` | Success | Command completed successfully |
| `1` | Spec error | `ParseError` or `ValidationError` from `deploko-spec` |
| `2` | API error | `ApiError` from Provisioner API (auth, server, network) |
| `3` | User abort | Destructive command called without `--confirm` |

All errors are caught in `main.rs` and mapped to these codes. Raw Rust panics or backtraces are never shown to the user.

---

## Config Resolution

```
Priority (highest → lowest):

1. DEPLOKO_API_TOKEN env var       → api_token
   DEPLOKO_API_URL env var         → api_base_url
2. ~/.config/deploko/config.toml
3. Compiled-in defaults
   api_base_url = "https://api.deploko.dev"
```

Config file is TOML. Written with `0o600` permissions on Unix (owner read/write only — contains API token).

---

## API Client Design

```
ApiClient
  ├── base_url: String
  ├── token: String
  └── inner: reqwest::Client
        ├── User-Agent: deploko-cli/{version}
        ├── Accept: application/json
        ├── Authorization: Bearer {token}  (default header)
        ├── connect_timeout: 30s
        ├── read_timeout: 120s
        └── TLS: rustls (no OpenSSL)

request_with_retry(method, path, body)
  ├── attempt 1
  ├── on 429 or 5xx → wait 1s → attempt 2
  ├── on 429 or 5xx → wait 2s → attempt 3
  ├── on 429 or 5xx → wait 4s → attempt 4 (final)
  ├── honor Retry-After header on 429
  └── do NOT retry on 4xx (except 429)
```

---

## Command Lifecycle

Every command follows this pattern:

```
1. Load CliConfig
2. (if spec required) parse_toml → validate → exit 1 if invalid
3. (if API required) verify token present → exit 2 with auth hint if missing
4. Execute API call(s)
5. Format and print output
6. Exit 0
```

Destructive commands (`down`, `restore`) add a guard step:

```
2.5 Check --confirm flag → if absent, print warning and exit 3
```

---

## Output Formatting

All commands support two output modes controlled by `--output`:

| Mode | Format | Use case |
|------|--------|----------|
| `human` (default) | Colored, emoji-prefixed, human-readable | Interactive terminal use |
| `json` | Raw JSON to stdout | CI pipelines, scripting, `jq` |

`--quiet` suppresses all progress output (spinners, `→` lines). Final result lines are always printed.
`--no-color` disables ANSI color codes (auto-detected if stdout is not a TTY).

---

## Auth Flow (`deploko auth login`)

```
CLI                          Browser                    localhost:9876
 │                              │                              │
 ├─ generate nonce              │                              │
 ├─ open browser ──────────────►│                              │
 │  deploko.dev/cli-auth        │                              │
 │  ?state={nonce}              │                              │
 │                              │ user clicks Authorize        │
 ├─ start local server ─────────┼──────────────────────────────►
 │                              │                              │
 │                              │◄── redirect with token+state─┤
 │◄─ receive callback ──────────┼──────────────────────────────┘
 │   validate state nonce       │
 │   extract token              │
 │   save to config.toml        │
 └─ print ✓ Logged in           │
```

---

## Key Design Decisions

### `deploko-spec` as a library dependency
The CLI delegates all spec parsing, validation, and compilation to the `deploko-spec` crate. The CLI owns no schema knowledge — it is purely a transport and UX layer. This keeps the two responsibilities cleanly separated and means spec logic is fully testable without a CLI invocation.

### No interactive prompts in `init` during piped input
`deploko init` detects whether stdin is a TTY. If not (piped or CI context), it errors with a clear message rather than hanging waiting for input.

### Polling over WebSockets for deployment status
`deploko up` uses HTTP polling (`GET /v1/deployments/{id}`) rather than a WebSocket connection. This is deliberately simpler — polling works through every proxy and firewall, and 3-second intervals are adequate for a provisioning workflow that takes tens of seconds to minutes.

### Log streaming via SSE
`deploko logs --follow` uses Server-Sent Events rather than WebSockets. SSE is one-directional, stateless on the client side, and reconnects automatically on network interruption — appropriate for a read-only log tail.

---

## Testing Strategy

```
Unit tests:     Clap argument parsing, CliConfig load/save, exit code mapping
Integration:    All commands against wiremock mock API server
Snapshots:      --help output, human-readable command output (insta)
No E2E:         No tests against real Provisioner API in CI
```

Integration tests use `wiremock::MockServer` to simulate the Provisioner API. Each test mounts the specific endpoints needed, runs the command via `assert_cmd`, and verifies stdout/stderr/exit code.
