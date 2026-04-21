# REST API Reference

The dashboard backend exposes a REST API on port 9119 (default). All endpoints return JSON unless noted.

**Base URL:** `http://127.0.0.1:9119`

## Authentication

The dashboard uses session tokens for write operations. The token is generated at server start and injected into the SPA. Read-only endpoints are unauthenticated.

For programmatic access, obtain the token from the running server's startup logs or use the SPA's `window.__HERMES_SESSION_TOKEN__`.

## Status

### GET /api/status

Server health and version info.

```bash
curl http://127.0.0.1:9119/api/status
```

```json
{
  "status": "ok",
  "version": "0.10.0",
  "pid": 12345,
  "uptime_seconds": 3600,
  "platform": "linux",
  "python_version": "3.12.0",
  "config_path": "/root/.hermes/config.yaml",
  "model": "xiaomi/mimo-v2-pro",
  "provider": "nous",
  "active_sessions": 3,
  "total_sessions": 47
}
```

## Configuration

### GET /api/config

Get current configuration (normalized, model as string).

### GET /api/config/defaults

Get default configuration values.

### GET /api/config/schema

Get config schema with dynamic field definitions, types, options, and tooltips. Used by the dashboard's config editor to render forms.

### GET /api/config/raw

Get raw YAML config file contents.

### PUT /api/config

Update configuration. Accepts the full config object.

```bash
curl -X PUT http://127.0.0.1:9119/api/config \
  -H "Content-Type: application/json" \
  -d '{"config": {"model": "xiaomi/mimo-v2-pro"}}'
```

### PUT /api/config/raw

Update raw YAML config file.

## Models

### GET /api/models

List available models grouped by provider, filtered by configured credentials.

```json
{
  "current_provider": "nous",
  "providers": {
    "nous": ["moonshotai/kimi-k2.6", "xiaomi/mimo-v2-pro", ...],
    "openrouter": ["anthropic/claude-opus-4.7", ...]
  }
}
```

### GET /api/model/info

Get resolved model metadata for the current model.

```json
{
  "model": "xiaomi/mimo-v2-pro",
  "provider": "nous",
  "auto_context_length": 1048576,
  "config_context_length": 0,
  "effective_context_length": 1048576,
  "capabilities": {
    "supports_tools": true,
    "supports_vision": false,
    "supports_reasoning": true,
    "context_window": 1048576
  }
}
```

## Sessions

### GET /api/sessions

List sessions with pagination.

```
GET /api/sessions?limit=50&offset=0
```

```json
{
  "sessions": [
    {
      "session_id": "cli_20260421_123456_abc123",
      "model": "xiaomi/mimo-v2-pro",
      "provider": "nous",
      "platform": "cli",
      "message_count": 42,
      "is_active": true,
      "started_at": 1713715200.0,
      "ended_at": null
    }
  ],
  "total": 47
}
```

### GET /api/sessions/search

Full-text search across session messages.

```
GET /api/sessions/search?q=github+repo&limit=20
```

### GET /api/sessions/{session_id}

Get session details.

### GET /api/sessions/{session_id}/messages

Get all messages in a session.

### DELETE /api/sessions/{session_id}

Delete a session.

## Agents

### POST /api/agents

Spawn a new background agent.

```bash
curl -X POST http://127.0.0.1:9119/api/agents \
  -H "Content-Type: application/json" \
  -d '{
    "goal": "Create a GitHub repo called my-project",
    "model": "xiaomi/mimo-v2-pro",
    "max_iterations": 90
  }'
```

```json
{
  "session_id": "web_20260421_123456_def456",
  "goal": "Create a GitHub repo called my-project",
  "status": "starting"
}
```

Leave `model` empty to use the default model.

### GET /api/agents

List all tracked agents (running + recently completed).

### GET /api/agents/{session_id}/stream

Stream agent events via Server-Sent Events (SSE).

```
GET /api/agents/{session_id}/stream
Accept: text/event-stream
```

Events:
```
event: status
data: {"state": "running"}

event: tool_start
data: {"tool": "terminal", "args": "git init"}

event: tool_complete
data: {"tool": "terminal", "result": "Initialized repo", "duration_ms": 1234}

event: text_delta
data: {"text": "I've created the repository..."}

event: step
data: {"iteration": 3, "max_iterations": 90}

event: status
data: {"state": "completed", "result": "Repo created at ..."}
```

### POST /api/agents/{session_id}/stop

Stop a running agent.

## Environment / API Keys

### GET /api/env

List all optional environment variables with their set/unset status (values are redacted).

### PUT /api/env

Set an environment variable.

```bash
curl -X PUT http://127.0.0.1:9119/api/env \
  -H "Content-Type: application/json" \
  -d '{"key": "OPENAI_API_KEY", "value": "sk-..."}'
```

### DELETE /api/env

Remove an environment variable.

### POST /api/env/reveal

Reveal the actual value of an environment variable (rate-limited, requires session token).

## Providers / OAuth

### GET /api/providers/oauth

List OAuth providers and their authentication status.

### POST /api/providers/oauth/{provider_id}/start

Start an OAuth device code flow. Returns a verification URL and device code.

### POST /api/providers/oauth/{provider_id}/submit

Submit a device code for verification.

### GET /api/providers/oauth/{provider_id}/poll/{session_id}

Poll for OAuth completion.

### DELETE /api/providers/oauth/{provider_id}

Revoke OAuth credentials for a provider.

## Logs

### GET /api/logs

Get recent log entries with filtering.

```
GET /api/logs?level=ERROR&limit=100&search=timeout
```

## Cron Jobs

### GET /api/cron/jobs

List all cron jobs.

### POST /api/cron/jobs

Create a new cron job.

```json
{
  "prompt": "Check disk usage and alert if over 80%",
  "schedule": "0 */6 * * *",
  "name": "disk-check"
}
```

### PUT /api/cron/jobs/{job_id}

Update a cron job.

### POST /api/cron/jobs/{job_id}/pause

Pause a cron job.

### POST /api/cron/jobs/{job_id}/resume

Resume a paused cron job.

### POST /api/cron/jobs/{job_id}/trigger

Manually trigger a cron job.

### DELETE /api/cron/jobs/{job_id}

Delete a cron job.

## Skills

### GET /api/skills

List installed skills.

### PUT /api/skills/toggle

Enable or disable a skill.

### GET /api/skills/marketplace

Browse available skills from the marketplace.

### POST /api/skills/install

Install a skill from the marketplace.

### DELETE /api/skills/{skill_name}

Uninstall a skill.

## Boards (Kanban)

### GET /api/boards

List all kanban boards.

### POST /api/boards

Create a new board.

### GET /api/boards/{board_id}

Get board details with columns and cards.

### PUT /api/boards/{board_id}

Update a board.

### POST /api/boards/{board_id}/columns

Add a column to a board.

### POST /api/boards/{board_id}/cards

Add a card to a column.

### PUT /api/boards/{board_id}/cards/{card_id}

Update a card (move, edit, etc.).

## Approvals

### GET /api/approvals

List pending approvals.

### POST /api/approvals/{approval_id}/approve

Approve a pending action.

### POST /api/approvals/{approval_id}/deny

Deny a pending action.

## Analytics

### GET /api/analytics/usage

Get usage analytics.

```json
{
  "total_sessions": 47,
  "total_messages": 3098,
  "total_tokens": 1234567,
  "by_provider": { "nous": 30, "openrouter": 17 },
  "by_model": { "xiaomi/mimo-v2-pro": 25, ... },
  "daily": [...]
}
```

## Activity

### GET /api/activity

Get recent activity feed.

```
GET /api/activity?limit=50
```

## Toolsets

### GET /api/tools/toolsets

List available toolsets and their status.
