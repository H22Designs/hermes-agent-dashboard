# Changelog

## 1.0.0 — 2026-04-21

### Fixed
- **Model dropdown double-prefix bug** — Agent spawn dropdown was prepending provider name to model IDs that already contain vendor paths (e.g., `nous/xiaomi/mimo-v2-pro` instead of `xiaomi/mimo-v2-pro`), causing 404 errors on the Nous Portal API
- **Config schema model options** — `/api/config/schema` endpoint now correctly handles aggregator provider model IDs without double-prefixing

### Pages
- Dashboard — operations overview with stats and charts
- Activity — real-time activity feed
- Gateway — platform connection monitoring
- Sessions — full session browser with FTS5 search
- Agents — multi-agent spawn and monitor with SSE streaming
- Config — schema-driven live configuration editor
- Keys — API key management with secure reveal
- Boards — kanban task management
- Approvals — dangerous action review queue
- Marketplace — skills marketplace
- Skills — installed skill management
- Cron — scheduled job management
- Logs — real-time log viewer
- Analytics — usage analytics and cost tracking
- Chat — direct agent chat interface

### API
- 45+ REST endpoints covering all agent operations
- Server-Sent Events for real-time agent monitoring
- Dynamic config schema with dropdown options and tooltips
- OAuth device flow support for provider authentication

### Tech Stack
- React 19, TypeScript 5.9, Vite 7
- Tailwind CSS 4, @nous-research/ui components
- react-router-dom v7
- FastAPI backend with Uvicorn
