<p align="center">
  <img src="assets/pyclaudir-logo.jpg" alt="pyclaudir" width="420">
</p>

# Nemo — voice + mobile extension of pyclaudir

[![CI](https://github.com/khamidov17/pyclaudir-nemo/actions/workflows/ci.yml/badge.svg)](https://github.com/khamidov17/pyclaudir-nemo/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.11%2B-3776AB)
![Flutter](https://img.shields.io/badge/flutter-android%20%7C%20ios-02569B)

**A private, owner-only AI assistant you can talk to: Telegram text, a real-time voice session, and a Flutter phone app that lets the agent operate the phone.**

> **Built on [pyclaudir](https://github.com/Rustam-Z/pyclaudir) by Rustam Zokirov** (MIT). The Telegram harness, Claude Code worker, MCP server, memory, reminders, skills and security rails are his work. This repository is a fork that adds a voice pipeline, a mobile app and a phone-control agent on top. See [What I added](#what-i-added) and [Credits](#credits).

## What and why

pyclaudir runs a persistent Claude Code agent behind a Telegram bot. Nemo extends that single text channel with two more: you can talk to the agent hands-free (wake word, streaming voice), and the agent can reach out to your phone (screenshots, taps, typing, opening apps) through an Android accessibility service. Everything is owner-only: messages from anyone else are dropped before they reach the database or the model.

## What I added

Derived from the git history (15 commits by khamidov17, 2026-06-04 to 2026-06-07, on top of 126 upstream commits by Rustam Zokirov):

- **Voice pipeline (`nemo-voice/`)** — an aiohttp/websockets server that bridges a browser or phone client to the Deepgram Voice Agent API (speech-to-text, LLM, text-to-speech in one streaming session), with barge-in, turn completion events, keep-alive, and a token-gated connection. Includes a small web client (`client/`) and a voice-side tool suite (`server/nemo_tools.py`).
- **Flutter app (`nemo-app/`, Android and iOS targets)** — chat list and chat screens, pairing with the backend, on-device wake word ("nemo", "hey nemo"), push-to-talk and live voice chat screens, biometric lock, a panic button, a foreground service, and an in-app "check for updates" flow.
- **Phone-control agent** — `pyclaudir/app_api.py` (authenticated FastAPI WebSocket bridge), `pyclaudir/phone_broker.py` (request/response correlation with per-command timeouts and a single control lease) and the `phone_action` MCP tool (`status`, `list_apps`, `screenshot`, `camera`, `ui_tree`, `tap`, `swipe`, `type`, `press`, `open`). The Android side is a Kotlin `AccessibilityService` plus method channels.
- **Smart routing and voice I/O** — `nemo_router.py` (cheap intent routing before the full agent), `stt.py` (Groq Whisper transcription), `tts.py` (Gemini TTS with Edge TTS fallback), a `send_voice_message` tool.
- **Prompting and engine fixes** — a trimmed Nemo system prompt (21.7 KB to 11.2 KB), bounded Claude Code session via compaction restore, app-origin reply routing.
- **Tests and CI** — a GitHub Actions workflow that runs the full test suite; tests that need the `claude` CLI or a Playwright browser skip themselves when those are missing.

## Architecture

```mermaid
flowchart LR
  subgraph Phone["nemo-app (Flutter)"]
    WW["Wake word (on-device)"]
    UI["Chat + voice UI"]
    ACC["Kotlin AccessibilityService"]
  end
  subgraph Voice["nemo-voice server"]
    VS["Voice session bridge"]
  end
  DG["Deepgram Voice Agent<br/>(STT + LLM + TTS)"]
  subgraph Core["pyclaudir core"]
    API["app_api (FastAPI WebSocket)"]
    TG["Telegram listener"]
    ENG["Engine + intent router"]
    CC["Claude Code worker"]
    MCP["MCP server + tools"]
    BRK["Phone broker"]
    DB[("SQLite + file memory")]
  end
  TGU["Telegram (owner only)"]

  WW --> UI
  UI <-- "audio / events" --> VS
  VS <--> DG
  UI <-- "chat + actions (token)" --> API
  TGU <--> TG
  TG --> ENG
  API --> ENG
  ENG --> CC
  CC <--> MCP
  MCP --> BRK
  BRK <--> API
  API <-. "tap / screenshot / type" .-> ACC
  ENG --> DB
```

Voice turn: the app streams 16 kHz PCM to the voice server, which relays it to Deepgram and sends synthesized audio and transcripts back. Text and agent work go over the app WebSocket into the same engine that serves Telegram. When the agent calls the `phone_action` tool, the broker sends the command to the paired phone and waits for the result.

## Tech stack

- Backend: Python 3.11+, python-telegram-bot, Starlette/FastAPI + uvicorn, aiosqlite, Pydantic, MCP SDK, Claude Code CLI as the agent runtime
- Voice: aiohttp, websockets, Deepgram Voice Agent API; optional Groq Whisper and Gemini/Edge TTS on the Telegram path
- Mobile: Flutter/Dart (speech_to_text, record, just_audio, web_socket_channel, local_auth, flutter_secure_storage), Kotlin accessibility service
- Tooling: uv, pytest, Docker Compose, GitHub Actions

## Quickstart

Prerequisites: Python 3.11+, [uv](https://docs.astral.sh/uv/), the Claude Code CLI logged in (`claude --version`), a Telegram bot token from @BotFather.

```bash
git clone https://github.com/khamidov17/pyclaudir-nemo && cd pyclaudir-nemo
cp .env.example .env            # fill in the variables below
cp access.json.example access.json
cp plugins.json.example plugins.json
cp prompts/project.md.example prompts/project.md
uv sync --extra dev
uv run python -m pyclaudir      # wait for "pyclaudir is live"
```

Or with Docker: `docker compose up -d --build`. Owner-specific values for the Nemo prompt (owner ID, channel IDs) are placeholders: see [NEMO_SETUP.md](NEMO_SETUP.md).

### Environment variables

| Variable | Used by | Notes |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | core | from @BotFather |
| `PYCLAUDIR_OWNER_ID` | core | your numeric Telegram user id |
| `PYCLAUDIR_MODEL`, `PYCLAUDIR_EFFORT` | core | model and effort for the Claude Code worker |
| `NEMO_APP_TOKEN` | app bridge | shared secret for the phone app; unset disables the bridge |
| `NEMO_APP_PORT` | app bridge | default `8765` |
| `GROQ_API_KEY` | STT | optional, Whisper transcription of voice notes |
| `GEMINI_API_KEY` | TTS | optional, falls back to Edge TTS |
| `DEEPGRAM_API_KEY` | voice server | required for the voice session |
| `VOICE_PORT`, `VOICE_HTTP_PORT` | voice server | defaults `3002` and `3001` |
| `NEMO_DEFAULT_CHAT_ID` | voice tools | your Telegram chat id (default `0`) |

See `nemo-voice/server/.env.example` for the full voice list.

### Voice server

```bash
cd nemo-voice/server
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # set DEEPGRAM_API_KEY and the rest
./start_servers.sh
```

### Mobile app

```bash
cd nemo-app
flutter pub get
flutter run                     # or: ../scripts/build_apk.sh
```

Pair the app with your backend URL and `NEMO_APP_TOKEN` on the pairing screen. Phone control on Android requires enabling the Nemo accessibility service in system settings.

## Testing

```bash
uv sync --extra dev
uv run pytest -q
```

CI runs this on every push and pull request. Tests that need the `claude` CLI or a Playwright browser are skipped automatically when those are unavailable. The voice server and Flutter app have no automated tests yet.

## Project structure

```
pyclaudir/            core harness (engine, MCP server, tools, Telegram I/O)
  app_api.py          phone app WebSocket bridge          [Nemo]
  phone_broker.py     phone command broker                [Nemo]
  nemo_router.py      intent routing                      [Nemo]
  stt.py / tts.py     speech-to-text / text-to-speech     [Nemo]
  tools/phone_action.py   phone control MCP tool          [Nemo]
nemo-voice/           Deepgram voice session server + web client   [Nemo]
nemo-app/             Flutter app + Kotlin accessibility service   [Nemo]
prompts/              system prompt (nemo-system.md) and project overlay
skills/               operator playbooks
docs/                 upstream manuals (deployment, tools, architecture)
tests/                pytest suite
```

## Roadmap

- Automated tests for the voice server and the Flutter app
- Refresh `nemo-voice/README.md` (it still describes the original Google ADK template)
- Narrow the app API CORS policy and add per-device tokens
- Demo recording of a voice session and a phone-control run

## Configuration (inherited from pyclaudir)

> **This README is the high-level intro.** Deeper material lives in
> [docs/](docs/) — full technical manual, deployment walkthrough, tools
> reference, and the systems pyclaudir descends from. Start at
> [docs/README.md](docs/README.md).

Out of the box: messaging, memory, reminders, web, vision. Want shell access? Code editing? Plug in any other MCP server — GitHub, Jira, Notion, Slack, your own — same one-entry pattern, stdio or remote HTTP/SSE with auth headers.

### Telegram @BotFather configs
- Disable "Allow groups" if you don't want others to add bot in groups. 
- Enable "Bot to bot communication" so that bot can see other bot's messages.

### The four setup files

| File | Tracked in git? | What it controls |
|---|---|---|
| `.env` | no | secrets — Telegram bot token, owner id, plus any credentials your `plugins.json` entries reference via `${VAR}` (the example file's Jira / GitLab / GitHub entries demonstrate the pattern) |
| `prompts/project.md` | no | persona — bot name, language, house rules, owner-specific instructions; appended to the shipped `prompts/system.md` |
| `plugins.json` | no | capability surface — what tools, skills, and MCPs are on |
| `access.json` | no | who can DM the bot or use it in groups (hot-reloaded, no restart) |

`.env.example`, `prompts/project.md.example`, `plugins.json.example`, and `access.json.example` are tracked so you have a starting point; the real files are gitignored so different deployments carry different config without fighting over the file. Without Docker, `access.json` is auto-created on first run with the safest default (`owner_only`, no allowlist) if you don't seed it from the example. Under Docker it must exist on the host before `docker compose up` (it's bind-mounted so `/allow` and `/deny` edits persist across restarts) — copy the example as shown in the Quickstart.

### What `plugins.json` controls

One file, four blocks. Edit and restart to apply.

```jsonc
{
  "tool_groups": {           // dangerous Claude Code built-ins, all off by default
    "bash":      false,      //   Bash, PowerShell, Monitor — shell execution
    "code":      false,      //   Edit, Write, Read, NotebookEdit, Glob, Grep, LSP
    "subagents": false       //   Agent — token-heavy, isolated context
  },
  "mcps": [                  // external MCP servers — stdio, http, or sse
    {                        //   stdio (local subprocess; auth via env)
      "name": "github",
      "type": "stdio",       //   optional; "stdio" is the default
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env":  { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}" },
      "allowed_tools": ["mcp__github"],
      "enabled": true
    },
    {                        //   http (remote server; auth via static headers)
      "name": "linear",
      "type": "http",
      "url": "https://mcp.linear.app/mcp",
      "headers": { "Authorization": "Bearer ${LINEAR_API_KEY}" },
      "allowed_tools": ["mcp__linear"],
      "enabled": true
    }
    // …Notion, Slack, Postgres, Playwright, your own — same shape; sse also supported
  ],
  "builtin_tools_disabled": [ // pyclaudir built-ins to hide from the agent
    // e.g. "create_poll", "stop_poll", "render_html", "render_latex", "send_photo"
  ],
  "skills_disabled": [       // skill directories under skills/ to hide
    // e.g. "render-style"
  ]
}
```

- **Tool groups.** Claude Code's dangerous built-ins (shell / code edit / subagents). All off by default. Flip to `true` and restart to unlock.
- **External MCPs.** Three transports supported, exactly as the [MCP spec](https://modelcontextprotocol.io) defines them: `stdio` (local subprocess, auth via `env`), `http` (remote streamable HTTP, auth via static `headers`), and `sse` (Server-Sent Events, same field shape as http). `${VAR}` references pull credentials from `.env`; if any required var is empty the MCP is silently skipped at boot. To stop advertising one without removing credentials, flip `"enabled": false`. Adding a new MCP (Linear, Notion, Slack, your own) is just a new array entry — no Python. Pyclaudir doesn't manage OAuth flows; supply an already-issued token via `${VAR}`.
- **Built-in tool toggles.** Names of pyclaudir built-ins (e.g. `create_poll`, `render_latex`) you want hidden. Filtered at MCP registration — the agent literally can't see them. A typo crashes boot with the available list.
- **Skill toggles.** Directory names under `skills/` to hide. The skill stays on disk but isn't listed or readable, so it can't be invoked.

A missing `plugins.json` boots locked-down (no integrations, no tool groups). A malformed file crashes boot loudly. Full schema reference: [docs/tools.md](docs/tools.md).

### `.env`

All settings come from environment variables (or `.env`). Full list in
[pyclaudir/config.py](pyclaudir/config.py). The ones you'll touch:

| Variable | Required | Notes |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | yes | from @BotFather |
| `PYCLAUDIR_OWNER_ID` | yes | your numeric Telegram user id |
| `PYCLAUDIR_MODEL` | yes | e.g. `claude-opus-4-7` |
| `PYCLAUDIR_EFFORT` | yes | `low` / `medium` / `high` / `max` |

Credentials for any external MCP you wire in live in `.env` and are
pulled into `plugins.json` via `${VAR}` references. 

### Access
Access lives in `access.json` at the repo root (hot-reloaded). One `policy`
gates DMs and groups: `owner_only` (default, owner DM only) · `allowlist`
(`allowed_users` for DMs, `allowed_chats` for groups) · `open` (everyone).
Owner-only commands: `/access`, `/allow`, `/deny`, `/policy`, `/kill`, `/health`, `/audit`.
Blocked DMs get one canned "this is a private assistant" reply on their
first message; blocked groups stay silent.

Details: [docs/documentation.md](docs/documentation.md).

## What pyclaudir can do

**communication:** send / reply / edit / delete text, emoji reactions, polls (regular + quiz, multi-answer, auto-close).

**media:** render HTML to PNG (tables, charts, diffs — Chart.js / D3 inline) and LaTeX to PNG (math via KaTeX), send back as inline photos. Read inbound photos (vision), text-like docs (md / txt / log / csv / json / yaml / code …), and PDFs (extracted text with `--- page N ---` markers).

**memory:** persistent markdown files under `data/memories/` (list / read / write / append / send-as-document), 64 KiB per file, read-before-write rail, survives restarts. Per-user / per-group / journal layout.

**search & history:** web search and web fetch (no internal / RFC1918 URLs). Read-only SQL SELECTs on the chat database (`messages`, `users`, `reminders`, ≤100 rows). Multi-hop reply-chain expansion.

**scheduling:** one-shot + cron-recurring reminders. Auto-seeded daily self-reflection skill that promotes corrections into durable rules with owner approval.

**self-edit:** append rules to `prompts/project.md` (owner-only); shipped `system.md` is git-tracked and not exposed.

**skills:** read operator-curated playbooks under `skills/` — `render-style` (house style for renders), `self-reflection` (learning loop). Reference skills are read on initiative; invoked skills require a real `<reminder>` envelope.

**opt-in:** shell (`Bash` / `PowerShell` / `Monitor`), code editing (`Edit` / `Write` / `Read` / `NotebookEdit` / `Glob` / `Grep` / `LSP`), and subagents (`Agent`) — all toggled in `plugins.json`. Off by default. Plug in any external MCP server the same way (the example file ships sample Jira / GitLab / GitHub entries to copy from).

**what can't do:** generate images. Send voice messages, GIFs, animations, stickers. Read voice / video / video notes / stickers (they arrive empty — ask for a screenshot or description). Moderate (mute / ban / kick / unban / member lists). Make phone calls or watch videos.

**How to make AI assistant more proactive?**
- Event subscribers: GitHub webhooks, file watchers, or a CI poller feed into the same engine as Telegram messages. The bot pings you when a PR review lands or a build fails, instead of you asking.
- Scheduled check-ins
- More reminders 
- Idle-time sweeps: if no Telegram message for N hours, run a low-stakes routine (lint, dep audit, memory cleanup) and only ping if it finds something.
- Self-followups

**Make it yours.** Almost every axis is pluggable without touching the core — drop a `BaseTool` into [pyclaudir/tools/](pyclaudir/tools/), append an MCP server to `plugins.json`, add a skill at `skills/<name>/SKILL.md`, reshape the persona in `prompts/project.md`, or run a fleet with separate `PYCLAUDIR_DATA_DIR` paths. Full recipes in [docs/documentation.md](docs/documentation.md#adding-a-new-tool).

Per-tool descriptions, the `plugins.json` schema, and how to add a new MCP / disable a built-in tool / hide a skill: [docs/tools.md](docs/tools.md).

## Security

Owner-only access policy; unauthorized users are dropped before persistence, memory, or model calls. The app bridge requires a shared token; keep it, your API keys and `.env` out of version control. Phone control grants the agent real control of the device, so only pair a phone you are willing to hand to it. Upstream security rails are described in [docs/documentation.md](docs/documentation.md#security-model).

## License

MIT. See [LICENSE](LICENSE). The original copyright notice of Rustam Zokirov is retained.

## Credits

- **[pyclaudir](https://github.com/Rustam-Z/pyclaudir)** by Rustam Zokirov, the foundation of this project (MIT).
- Voice server scaffold adapted from a Google ADK streaming sample, now backed by the Deepgram Voice Agent API.
- Nemo extensions by [khamidov17](https://github.com/khamidov17).
