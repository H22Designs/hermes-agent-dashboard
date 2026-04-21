# Dashboard Pages Guide

The dashboard includes 18 pages covering every aspect of agent management.

## Status (`/`)

The main status page shows:
- **System health** — CPU, memory, disk usage
- **Agent status** — running agent count, active sessions
- **Model info** — current model, context length, capabilities (tools, vision, reasoning)
- **Provider status** — connection state, auth validity
- **Quick stats** — total sessions, messages, tokens used

## Dashboard (`/dashboard`)

Operations overview with:
- Session activity timeline
- Agent spawn rate
- Token usage charts
- Cost tracking
- Error rate monitoring

## Activity (`/activity`)

Real-time activity feed showing:
- Agent spawns and completions
- Tool executions
- Config changes
- Skill installations
- OAuth events

Each entry shows timestamp, actor, action type, and details.

## Gateway (`/gateway`)

Platform connection status:
- **Telegram** — bot connected, webhook status, active chats
- **Discord** — bot connected, guild count, channel activity
- **Slack** — app connected, workspace info
- **WhatsApp** — connection status
- **CLI** — active terminal sessions

## Sessions (`/sessions`)

Full session management:
- **Browse** — paginated list of all sessions
- **Search** — FTS5 full-text search across all messages
- **Filter** — by platform, model, provider, date range, active/inactive
- **Inspect** — click to view full conversation with tool calls
- **Delete** — remove sessions and their data

## Agents (`/agents`)

Multi-agent orchestration:
- **Spawn** — launch background agents with custom goals and model selection
- **Monitor** — real-time event streaming via SSE (tool starts, completions, text deltas)
- **Stop** — terminate running agents
- **History** — view completed agent results

### Model Selection
The model dropdown shows available models grouped by provider. Models are fetched from `/api/models` and filtered by configured credentials. For aggregator providers (Nous Portal, OpenRouter), model IDs use the full `vendor/model` format.

## Config (`/config`)

Live configuration editor:
- **Schema-driven** — fields, types, and options from `/api/config/schema`
- **Dropdowns** — model selection, provider choice, enum fields
- **Tooltips** — hover explanations for every field
- **Validation** — client and server-side validation
- **Raw mode** — toggle to edit raw YAML directly
- **Categories** — grouped by function (general, agent, display, etc.)

## Keys (`/env`)

API key management:
- **List** — all optional environment variables with status (set/unset)
- **Add** — set new API keys
- **Remove** — delete API keys
- **Reveal** — show actual values (rate-limited, requires auth)
- **Descriptions** — each key has a tooltip explaining what it's for

## Boards (`/boards`)

Kanban-style task management:
- **Create boards** — multiple boards for different projects
- **Columns** — customizable workflow stages (To Do, In Progress, Done)
- **Cards** — task items with title, description, labels
- **Drag and drop** — move cards between columns
- **Agent integration** — agents can read/write board state

## Approvals (`/approvals`)

Review queue for dangerous agent actions:
- **Pending** — actions awaiting human approval
- **Details** — full command/action preview with risk assessment
- **Approve/Deny** — one-click decision with optional note
- **History** — past approval decisions

## Marketplace (`/marketplace`)

Skills marketplace:
- **Browse** — available skills with descriptions and ratings
- **Install** — one-click skill installation
- **Categories** — skills organized by function
- **Search** — find skills by name or description

## Skills (`/skills`)

Installed skill management:
- **List** — all installed skills
- **Enable/Disable** — toggle skills per platform
- **Details** — view skill contents and metadata
- **Uninstall** — remove skills

## Cron (`/cron`)

Scheduled job management:
- **List** — all cron jobs with schedule and status
- **Create** — new scheduled tasks with cron expressions
- **Pause/Resume** — toggle job execution
- **Trigger** — manually run a job
- **Edit** — modify schedule or prompt
- **Delete** — remove jobs

## Logs (`/logs`)

Real-time log viewer:
- **Stream** — live log tail
- **Filter** — by level (DEBUG, INFO, WARNING, ERROR)
- **Search** — text search in log entries
- **Time range** — filter by timestamp

## Analytics (`/analytics`)

Usage analytics:
- **Token usage** — by model, provider, session
- **Cost tracking** — estimated costs by provider
- **Session stats** — sessions per day, average length
- **Tool usage** — most-used tools, success rates
- **Error rates** — failures by type

## Chat (`/chat`)

Direct agent chat interface:
- **Real-time** — streaming responses
- **Tool visibility** — see tool calls as they happen
- **Model switch** — change model mid-conversation
- **History** — persistent chat history

## Extending the Dashboard

### Adding a New Page

1. Create `web/src/pages/YourPage.tsx`
2. Add route in `web/src/App.tsx`
3. Add nav entry in `BUILTIN_NAV` array
4. Add API endpoint in `hermes_cli/web_server.py`

See the [hermes-webui-new-page](https://github.com/NousResearch/hermes-agent/tree/main/hermes/skills/development/hermes-webui-new-page) skill for a guided walkthrough.
