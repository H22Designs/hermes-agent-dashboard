# Hermes Agent Dashboard

Operations dashboard for AI agent management — built as part of [Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research.

Monitor sessions, spawn sub-agents, manage configuration, review logs, track cron jobs, browse skills, and control your AI agent fleet from a single web interface.

```
┌─────────────────────────────────────────────────────────────┐
│  Hermes Agent Dashboard                                     │
├──────────┬──────────────────────────────────────────────────┤
│          │                                                  │
│  Status  │  Real-time agent monitoring                      │
│  Sessions│  Session history with message search             │
│  Agents  │  Spawn and manage sub-agents                     │
│  Config  │  Live configuration editing                      │
│  Gateway │  Platform connection status                      │
│  Boards  │  Kanban-style task management                    │
│  Skills  │  Browse, install, and manage skills              │
│  Cron    │  Scheduled job management                        │
│  Logs    │  Real-time log streaming                         │
│  Keys    │  API key management                              │
│          │                                                  │
└──────────┴──────────────────────────────────────────────────┘
```

## Features

- **Real-time agent monitoring** — watch agents execute tools in real-time via Server-Sent Events
- **Multi-agent spawning** — launch background agents with any configured model
- **Session management** — browse, search, and delete conversation sessions
- **Configuration editor** — live schema-driven config with dropdowns, tooltips, and validation
- **API key management** — add/remove provider credentials with secure reveal
- **OAuth provider setup** — interactive OAuth flows for Nous Portal, OpenAI Codex, etc.
- **Cron job scheduler** — create, pause, resume, and trigger scheduled tasks
- **Skills marketplace** — browse, install, and toggle agent skills
- **Kanban boards** — drag-and-drop task boards for project management
- **Approval queue** — review and approve/deny dangerous agent actions
- **Analytics dashboard** — usage stats, token counts, cost tracking
- **Log viewer** — filterable, real-time log streaming
- **Multi-theme** — light/dark/mono themes with i18n support (EN/ZH)

## Quick Start

The dashboard is a component of [Hermes Agent](https://github.com/NousResearch/hermes-agent). To use it, install Hermes Agent and launch the dashboard:

```bash
# Install Hermes Agent
pip install hermes-agent

# Or from source
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
pip install -e .

# Start the dashboard
hermes dashboard
```

The dashboard will be available at `http://127.0.0.1:9119`.

For detailed installation, configuration, and deployment instructions, see:

- [INSTALL.md](INSTALL.md) — Installation and setup
- [CONFIG.md](CONFIG.md) — Configuration reference
- [API.md](API.md) — REST API reference
- [PAGES.md](PAGES.md) — Dashboard pages guide
- [DEPLOY.md](DEPLOY.md) — Production deployment (systemd, nginx, Docker)

## Architecture

```
┌──────────────────────────────────────────────┐
│  Browser (React 19 + Vite 7 + Tailwind 4)   │
│  web/src/                                     │
│    pages/    — 18 dashboard pages            │
│    components/ — reusable UI components       │
│    lib/api.ts — typed API client              │
└───────────────┬──────────────────────────────┘
                │ HTTP / SSE
┌───────────────▼──────────────────────────────┐
│  FastAPI Server (hermes_cli/web_server.py)   │
│    45+ REST endpoints                        │
│    SSE streaming for agent events            │
│    Static file serving (web_dist/)           │
│    Session token auth                        │
└───────────────┬──────────────────────────────┘
                │
┌───────────────▼──────────────────────────────┐
│  Hermes Agent Core                           │
│    AIAgent — conversation loop               │
│    SessionDB — SQLite + FTS5 search          │
│    Config — YAML config management           │
│    Cron — scheduled job scheduler            │
│    Skills — skill discovery and loading      │
└──────────────────────────────────────────────┘
```

## Tech Stack

| Layer       | Technology                                   |
|-------------|----------------------------------------------|
| Frontend    | React 19, TypeScript 5.9, Vite 7             |
| Styling     | Tailwind CSS 4, @nous-research/ui components |
| Routing     | react-router-dom v7                          |
| Backend     | Python 3.11+, FastAPI, Uvicorn               |
| Database    | SQLite with FTS5 full-text search            |
| Real-time   | Server-Sent Events (SSE)                     |
| Auth        | Session tokens, OAuth 2.0 device flow        |

## License

MIT — see [LICENSE](LICENSE) for details.

## Links

- [Hermes Agent Repository](https://github.com/NousResearch/hermes-agent)
- [Nous Research](https://nousresearch.com)
- [Nous Portal](https://portal.nousresearch.com)
