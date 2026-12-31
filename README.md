# copilot-tracer

Real-time tracing and prompt-refinement companion for **GitHub Copilot CLI**, **Claude Code**, **OpenAI Codex CLI**, the **VS Code Copilot extension**, and **OpenCode**.

Captures every prompt, response, token usage, AI credits, tool calls, and duration — all in one place. Runs as a background daemon that collects data from all your projects automatically. Includes a web dashboard with project overview and per-project live tracing.

---

## Features

- **Daemon mode** — install once, run forever. Collects traces from all projects automatically
- **Auto project detection** — detects project from `github.copilot.git.repository` in OTLP spans
- **Zero-intrusion capture** — uses each tool's built-in telemetry or event bus. Set env vars (or, for Codex, one config block; for OpenCode, the bundled plugin), done.
- **Works everywhere** — captures GitHub Copilot CLI, Claude Code, Codex CLI, VS Code Copilot Chat, and OpenCode sessions
- **Dashboard** — overview of all projects with token usage, credits, and session counts
- **Live tracer** — real-time trace table per project with detail panel
- **Prompt refinement** — rewrites prompts with stronger instructions and less noise
- **AI Credits tracking** — matches exactly what Copilot terminal reports (e.g. `2.59 cr`)
- **Persistent storage** — SQLite at `~/.copilot-tracer/traces.db`, survives restarts

---

## Quick Start (one-time setup)

```bash
npm install -g copilot-tracer
copilot-tracer --setup --daemon
```

This will:
1. Detect your Copilot CLI, VS Code, Claude Code, Codex CLI, and OpenCode installation
2. Patch `~/.zshrc` with OTEL env vars
3. Patch VS Code `settings.json` with terminal env vars
4. Enable Claude Code OTLP logs/events and enhanced beta traces
5. Install Claude Code hooks into `~/.claude/settings.json` (merged with any hooks you
   already have — nothing is overwritten)
6. Install the OpenCode plugin (if OpenCode is found) at `~/.config/opencode/plugins/copilot-tracer.js`
7. Patch `~/.codex/config.toml`'s `[otel]` block, if Codex CLI is installed
8. Start the daemon on port 4747

Then apply env vars in your current shell:

```bash
source ~/.zshrc
```

Restart VS Code once, restart Claude Code to pick up the hooks, and restart any running
OpenCode sessions. After that, the daemon collects traces from all your Copilot, Claude
Code, and OpenCode sessions automatically. Claude Code content flags are enabled by setup
so prompts and responses can be displayed in the local dashboard.

Open **http://localhost:4747** to see the dashboard.

---

## How It Works

```
┌───────────────────────────────────────────────────────────────────────┐
│  copilot-tracer --daemon (runs once, stays running)                    │
│                                                                        │
│  OTLP Receiver ← Copilot CLI + Claude Code + Codex CLI + VS Code       │
│  (auto-detects project from github.copilot.git.repository / codex.cwd) │
│                                                                        │
│  Claude hook receiver ← Claude Code hooks (turn lifecycle)             │
│  (POST /claude/hook — enriched by the OTLP stream above)               │
│                                                                        │
│  OpenCode hook receiver ← OpenCode plugin                              │
│  (POST /opencode/hook — session/message/tool lifecycle)                │
│                                                                        │
│  SQLite DB → Dashboard + Live Tracer (Socket.io)                       │
└───────────────────────────────────────────────────────────────────────┘

Copilot CLI / Claude Code / Codex CLI / VS Code Copilot Chat
         │
         │  OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4747
         │  (Codex CLI instead uses its own [otel] block in ~/.codex/config.toml)
         ↓
   POST /v1/traces and /v1/logs (OpenTelemetry OTLP JSON)
         │
         ↓
   copilot-tracer parses spans and events → tokens, credits, tool calls
         │
         ↓
   SQLite DB (~/.copilot-tracer/traces.db)
         │
         ├→ Dashboard: all projects overview
         └→ Live Tracer: real-time per-project view
```

---

## Usage

### Daemon mode (recommended)

```bash
# First time: setup + start daemon
copilot-tracer --setup --daemon

# Subsequent starts
copilot-tracer --daemon

# Custom port
copilot-tracer --daemon --port 8080
```

### Normal mode (legacy)

Per-session mode with optional ACP proxy for live CLI tracing:

```bash
# Web UI only (read from DB)
copilot-tracer --ui web --no-proxy

# With project path
copilot-tracer --ui web --no-proxy --project-path /path/to/repo

# With ACP proxy (wraps copilot CLI)
copilot-tracer --ui web
```

### Setup only

```bash
# Just patch env vars without starting
copilot-tracer --setup
```

---

## Dashboard

Open http://localhost:4747 after starting the daemon.

- **Summary cards** — total projects, sessions, tokens, credits
- **Project cards** — each project shows path, session count, tokens, credits, last active
- **Project filter** — search projects by path, local path, or repository URL
- **Click a project** → opens live tracer filtered to that project
<img width="737" height="410" alt="image" src="https://github.com/user-attachments/assets/dc20653b-8774-46b3-9a42-6e7bb934aded" />

---

## Work Items

Traces are grouped into work items so you can see effort per ticket instead of
per prompt. When a prompt mentions a ticket, the tracer records the reference
and attaches the trace to a work item for that project.

Recognised references:

| Source | Example |
|--------|---------|
| Jira | `ABC-123`, `https://jira.acme.com/browse/ABC-123` |
| GitHub issue | `https://github.com/acme/app/issues/42`, `acme/app#42` |
| GitHub PR | `https://github.com/acme/app/pull/7` |
| Azure DevOps | `https://dev.azure.com/org/project/_workitems/edit/9001` |
| Linear | `https://linear.app/team/issue/ENG-88/title` |

Extraction is deterministic: no model call, no network, nothing added to the
ingestion latency. Prompts are also classified as feature, bug, task, refactor,
investigation, documentation, operations, or unknown. A prompt with no ticket
reference is left alone and shows up in the uncategorized inbox, where you can
attach it to a work item by hand.

Standards that look like ticket keys (`UTF-8`, `SHA-256`, `RFC-2119`) are
ignored.

### API

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/api/projects/:id/work-items?status=` | List work items for a project |
| `GET` | `/api/projects/:id/uncategorized-traces?limit=` | Traces not yet grouped |
| `POST` | `/api/projects/:id/work-items/backfill` | Group traces captured before this feature existed |
| `GET` | `/api/work-items/:id` | One work item with references and linked traces |
| `POST` | `/api/work-items` | Create a work item by hand |
| `PATCH` | `/api/work-items/:id` | Edit title, summary, kind, status, acceptance criteria |
| `GET` | `/api/work-items/:id/draft` | Preview a generated draft without saving it |
| `POST` | `/api/work-items/:id/draft` | Regenerate summary, criteria and kind from linked prompts |
| `POST` | `/api/work-items/:id/refresh-evidence` | Re-read local git for commits and branches citing the ticket |
| `DELETE` | `/api/work-items/:id` | Delete a work item |
| `POST` | `/api/work-items/:id/traces` | Attach a trace (`{ "traceId": "..." }`) |
| `DELETE` | `/api/work-items/:id/traces/:traceId` | Detach a trace |

Existing history is not grouped automatically. Run the backfill once:

```bash
curl -X POST "http://localhost:4747/api/projects/$(node -e 'console.log(encodeURIComponent(process.argv[1]))' 'project:/path/to/repo')/work-items/backfill"
```

Design notes live in `docs/work-items-productivity-design.md`. Measured grouping
quality and the decision not to add similarity scoring or AI enrichment are in
`docs/work-items-evaluation.md`. Re-measure with `npm run eval:work-items`,
which fails if precision drops below 95% or if any sensitive-looking value is
read as a ticket. `npm run demo:work-items` boots a seeded throwaway daemon for
manual clicking; a browser walkthrough with screenshots is in
`docs/screenshot/work-items/`, with the suggestion tier in
`docs/screenshot/suggestions/` and the analytics tab in
`docs/screenshot/analytics/`. How the suggestion thresholds and the analytics
measures were chosen is written up in `docs/work-items-phase-5-7.md`.

### Workspace

Click a project card on the dashboard to open its workspace at
`#/project?project=<id>`.

**Work items tab.** One card per work item with its ticket reference, kind,
status, linked prompt count, tokens, and cost. Filter by status. Click a card to
edit the title, summary, kind, status, and acceptance criteria, or to unlink a
prompt. Editing a generated summary or criteria marks them as yours, so they
will not be overwritten later.

**Generate draft.** Rebuilds the summary, acceptance criteria and kind from the
prompts linked to the item. Criteria come from bullets under an "acceptance
criteria" heading and from any line stating an obligation ("must", "should",
"needs to"). Fields you edited are left alone. Nothing leaves your machine:
the draft is plain text parsing, not a model call.

**Git evidence.** "Check git evidence" reads the current branch, the origin
remote, and the last 50 commits of the project checkout, then keeps the commits
whose subject cites one of the item's ticket keys. It only reads. Evidence never
moves an item to done by itself, and the API returns 409 unless the request
carries `confirmCompletion: true`. Projects detected from a repository URL have
no checkout on this machine, so they report an explicit evidence error instead
of silently showing nothing.

**Inbox tab.** Prompts in the project that no work item has claimed. Attach one
to an existing item or spin up a new item from it, or dismiss it as not work.

**Suggestions.** When a prompt carries no ticket key but reads like an open
item, the inbox shows a suggested match inline with Accept and No buttons. A
suggestion is never a link. Nothing moves until you click. Matching runs on
distinctive words only: "dashboard", "api", "test", "bug" and friends are
stripped first, so "fix the dashboard API" and "update the dashboard API code"
score zero against each other instead of collapsing into one item. When more
than one item could match, all candidates are flagged ambiguous and the prompt
asks you to pick. Accepting one rejects the rest for that prompt.

**Productivity tab.** Totals for the project, then the most expensive work,
what was recently completed, and breakdowns by kind and by status. Cycle time
is measured from `work_item_status_history`, not `updated_at`, so editing a
title does not reset the clock. A dash means no data, which is deliberate:
"nothing completed yet" and "completed instantly" must not look alike.

The Grouping quality panel at the bottom carries the six measures the design
says to watch before adding more automation: how many prompts got a candidate,
how many auto-links survived, what share of suggestions you accepted, what is
still unlinked, how many merges and splits you had to make, and how many
completions had real evidence. `GET /api/analytics` returns the same numbers
across every project.

**Group past traces.** Runs the backfill over existing history. Needed once
after upgrading, since extraction only fires on newly captured traces.

---

## Live Tracer

Real-time trace table for a specific project.

**Table columns:**
| Date/Time | Prompt | AI Credits | Duration | Cached | Written | Reasoning | Skills | Agents | MCPs |

**Interactive features:**
- Click any row → detail panel: full prompt, response, reasoning, call graph
- Click AI Credits → cost breakdown per token type
- Click Reasoning → full reasoning text
- Click Skills / Agents / MCPs → filtered call list
- Real-time updates via Socket.io

<img width="1504" height="742" alt="image" src="https://github.com/user-attachments/assets/f334108f-c587-4228-8120-7dac2f85f90b" />

<img width="1061" height="696" alt="image" src="https://github.com/user-attachments/assets/1555d5a2-dbca-4f1d-b102-3d2865dcee68" />

---

## Prompt Refinement

The web UI includes a prompt optimizer. Click "Refine Prompt" in the trace detail panel.

Techniques applied:
- Role grounding, imperative clarity, output format, chain-of-thought
- Noise removal, constraint injection, redundancy cleanup

---

## CLI Flags

| Flag | Description |
|------|-------------|
| `--daemon` | Run as background daemon (always-on OTLP receiver) |
| `--setup` | Auto-detect and configure env vars |
| `--port <port>` | Web UI port (default: 4747) |
| `--ui <mode>` | UI mode: console \| web \| both (normal mode only) |
| `--no-proxy` | Web/console only, no ACP proxy (normal mode only) |
| `--project-path <path>` | Project source path (normal mode only) |
| `--session <id>` | Custom session ID (normal mode only) |
| `--debug` | Verbose logging |

---

## Manual Setup (alternative)

Add to `~/.zshrc`:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4747
export OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true
export COPILOT_OTEL_ENABLED=true

# Claude Code telemetry
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1
export OTEL_LOGS_EXPORTER=otlp
export OTEL_TRACES_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=http/json
export OTEL_LOG_USER_PROMPTS=1
export OTEL_LOG_ASSISTANT_RESPONSES=1
```

Claude Code exports standard OTLP logs/events and optional beta traces. See
[Anthropic's monitoring documentation](https://code.claude.com/docs/en/monitoring-usage)
for protocol and content controls.

### Claude Code hooks (required for full session capture)

Telemetry alone can't reconstruct a multi-prompt Claude session: its log events are
correlated by `prompt.id` while its spans are correlated by OTLP `traceId`, and neither
key is always present. The result is turns with no token usage that never leave the
`running` state.

So the tracer also registers [hooks](https://code.claude.com/docs/en/hooks), which give
it an ordered, complete lifecycle — every prompt, every tool call, every turn boundary.
The two halves join on `prompt_id`, which Claude documents as matching the OTLP
`prompt.id` attribute:

- **Hooks** own the turn and tool lifecycle.
- **OTLP** enriches those turns with tokens, model and cost.

`copilot-tracer --setup` writes this for you. To add it by hand, merge the following into
`~/.claude/settings.json` (keep any hooks you already have — Claude runs all of them):

```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "http", "url": "http://localhost:4747/claude/hook", "timeout": 5 }] }
    ]
  }
}
```

Setup subscribes to `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`,
`PostToolUseFailure`, `Stop`, `StopFailure` and `SessionEnd` using the same handler.

The receiver always answers `204 No Content`, which the hooks spec defines as "no
decision", so it can never block a tool call, deny a permission, or stop a turn. If the
daemon isn't running, Claude treats the connection failure as a non-blocking error and
your session continues normally.

If hooks are unavailable (older Claude Code, `disableAllHooks`, remote sessions), the
tracer falls back to its original OTLP-only handling.

### OpenCode plugin (required for OpenCode session capture)

[OpenCode](https://opencode.ai) has no OTLP exporter, so — unlike Copilot CLI, Claude
Code, and VS Code — it can't be wired up with env vars alone. Instead, copilot-tracer
ships a small [OpenCode plugin](https://opencode.ai/docs/plugins/) that hooks into
OpenCode's own event bus and forwards each session/message/tool lifecycle event to the
daemon over HTTP:

- **Plugin** (`assets/opencode-plugin/copilot-tracer.js`) — subscribes to OpenCode's
  `session.created`, `message.updated`, `tool.execute.before`/`tool.execute.after`,
  `session.idle`, and `session.error` events, and `POST`s each one to
  `http://localhost:4747/opencode/hook`.
- **Receiver** (`src/openCodeHooks.ts` → `src/openCodeSession.ts`) — since OpenCode has
  no separate telemetry stream to enrich from, the hook payload is the single source of
  truth for a turn's prompt, response, tool calls, token usage, and cost. Turns are
  matched by `(session_id, message_id)`; tool calls by `(message_id, tool_call_id)`.
  Turns left open for 30 minutes with no completion signal are auto-closed as errored.
- Project grouping prefers the session's git remote URL (same precedence as the OTLP
  receiver), falling back to the working directory path, so an OpenCode session in the
  same repo as a Copilot CLI or Claude Code session joins the same project.

`copilot-tracer --setup` detects the OpenCode CLI and installs the plugin for you at
`~/.config/opencode/plugins/copilot-tracer.js` (existing installs are updated in place if
the daemon port changes; the step is skipped harmlessly if OpenCode isn't found or the
plugin directory isn't writable). To install it by hand, copy
`assets/opencode-plugin/copilot-tracer.js` to `~/.config/opencode/plugins/copilot-tracer.js`
and start a new OpenCode session — no other configuration is required.

Like the other receivers, `POST /opencode/hook` always answers `204 No Content`, so a
daemon that's slow, unreachable, or down can never block or fail an OpenCode session.

### OpenAI Codex CLI

Codex CLI ships its own OTLP exporter (`codex-otel`) that emits **log** records —
`codex.conversation_starts`, `codex.user_prompt`, `codex.tool_decision`,
`codex.turn_cost`, `codex.sse_event` — to the same `/v1/logs` route Claude Code uses.
It's configured via a `[otel]` table in `~/.codex/config.toml`, not environment
variables:

```toml
[otel]
environment = "dev"
exporter = { otlp-http = { endpoint = "http://localhost:4747", protocol = "binary" } }
log_user_prompt = true
```

`copilot-tracer --setup` detects a local Codex CLI install and writes this block for
you (leaving any existing `[otel]` config alone with a warning instead of overwriting
it). Codex sessions are namespaced (`codex:...`) so they never collide with Copilot or
Claude Code sessions, and cost is computed from `src/codexPricing.ts`'s OpenAI rate
table. As with Claude Code, an unrecognized Codex event is ignored rather than causing
an error.

For VS Code, add to `~/Library/Application Support/Code/User/settings.json`:

```json
"terminal.integrated.env.osx": {
  "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4747",
  "OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT": "true",
  "COPILOT_OTEL_ENABLED": "true"
}
```

---

## Storage

Traces persist to `~/.copilot-tracer/traces.db` (SQLite). Safe to keep across sessions.

---

## Build & Publish

```bash
npm install
npx tsc          # compile to dist/
```

To publish a new release to npm:

```bash
# Login first
npm login

# Patch version (1.0.4 → 1.0.5)
bash scripts/publish.sh

# Minor version
bash scripts/publish.sh minor

# Major version
bash scripts/publish.sh major

# Beta pre-release
bash scripts/publish.sh --tag beta --pre beta
```

The script will:
1. Check npm authentication
2. Verify git working tree is clean
3. Type-check + build
4. Verify `better-sqlite3` native module loads
5. Show files that will be published (dry-run preview)
6. Prompt for confirmation
7. `npm publish`, commit the version bump, and create a git tag

After publishing:

```bash
git push && git push origin v<new-version>
```
