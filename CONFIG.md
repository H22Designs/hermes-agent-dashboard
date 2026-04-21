# Configuration Reference

All configuration lives in `~/.hermes/config.yaml`. The dashboard provides a live editor at `/config`, but you can also edit the file directly.

## Configuration File Location

```
~/.hermes/config.yaml       # Main config
~/.hermes/.env               # API keys (never committed)
~/.hermes/sessions/          # Session database
~/.hermes/skills/            # Installed skills
```

## Quick Reference

```yaml
model:
  default: xiaomi/mimo-v2-pro
  provider: nous
  base_url: https://inference-api.nousresearch.com/v1

agent:
  max_turns: 90
  reasoning_effort: high

terminal:
  backend: local
  timeout: 180

display:
  compact: true
  personality: technician
  streaming: true
  show_reasoning: true

memory:
  memory_enabled: true
  provider: holographic

tts:
  provider: neutts

stt:
  enabled: true
  provider: local
```

## Model Configuration

### Basic (Single Provider)

```yaml
model:
  default: xiaomi/mimo-v2-pro
  provider: nous
  base_url: https://inference-api.nousresearch.com/v1
```

### With Context Length Override

```yaml
model:
  default: xiaomi/mimo-v2-pro
  provider: nous
  base_url: https://inference-api.nousresearch.com/v1
  context_length: 524288   # Override auto-detected context length (0 = auto)
```

### Fallback Model

When the primary provider is unavailable (rate limits, overload, errors):

```yaml
fallback_model:
  provider: openrouter
  model: anthropic/claude-sonnet-4
```

Supported fallback providers: `openrouter`, `openai-codex`, `nous`, `zai`, `kimi-coding`, `minimax`.

## Agent Settings

```yaml
agent:
  max_turns: 90                    # Max tool-calling iterations per conversation
  gateway_timeout: 1800            # Gateway session timeout (seconds)
  restart_drain_timeout: 60        # Drain time before restart
  service_tier: ''                 # OpenAI service tier (e.g., 'priority')
  tool_use_enforcement: auto       # 'auto', 'strict', 'off'
  gateway_timeout_warning: 900     # Warn before timeout (seconds)
  gateway_notify_interval: 600     # Notification interval (seconds)
  reasoning_effort: high           # 'minimal', 'low', 'medium', 'high'
```

## Terminal Settings

```yaml
terminal:
  backend: local                   # 'local', 'docker', 'ssh', 'modal', 'daytona', 'singularity'
  modal_mode: auto                 # 'auto', 'always', 'never'
  cwd: .                           # Working directory
  timeout: 180                     # Command timeout (seconds)
  persistent_shell: true           # Reuse shell sessions
  # Docker-specific
  docker_image: nikolaik/python-nodejs:python3.11-nodejs20
  container_cpu: 1
  container_memory: 5120           # MB
  container_disk: 51200            # MB
```

## Display Settings

```yaml
display:
  compact: true                    # Compact output mode
  personality: technician          # Response personality
  resume_display: full             # 'full', 'compact', 'minimal'
  busy_input_mode: interrupt       # 'interrupt', 'queue', 'reject'
  show_reasoning: true             # Show model reasoning/thinking
  streaming: true                  # Stream responses
  final_response_markdown: strip   # 'strip', 'keep', 'render'
  inline_diffs: true               # Show diffs inline for file edits
  show_cost: true                  # Show token cost
  skin: mono                       # Theme: 'default', 'mono', etc.
  tool_progress: all               # 'all', 'important', 'none'
  tool_preview_length: 50          # Preview chars for tool results
  platforms:
    telegram:
      show_reasoning: false        # Platform-specific overrides
```

## Memory Settings

```yaml
memory:
  memory_enabled: true             # Enable persistent memory
  user_profile_enabled: true       # Track user profile
  memory_char_limit: 2200          # Memory store size limit
  user_char_limit: 1375            # User profile size limit
  provider: holographic            # 'holographic', 'simple'
```

## Delegation Settings

Route sub-agents to cheaper/faster models:

```yaml
delegation:
  model: google/gemini-3-flash-preview
  provider: openrouter
  max_iterations: 50
  reasoning_effort: medium
```

Or use a direct endpoint:

```yaml
delegation:
  base_url: https://your-endpoint.com/v1
  api_key: sk-...
  model: your-model-name
  max_iterations: 50
```

## Text-to-Speech

```yaml
tts:
  provider: neutts                  # 'neutts', 'elevenlabs', 'openai', 'xai', 'mistral', 'edge'
  edge:
    voice: en-US-AriaNeural
  elevenlabs:
    voice_id: pNInz6obpgDQGcFmaJgB
    model_id: eleven_multilingual_v2
  openai:
    model: gpt-4o-mini-tts
    voice: alloy
  neutts:
    model: neuphonic/neutts-air-q4-gguf
    device: cpu
```

## Speech-to-Text

```yaml
stt:
  enabled: true
  provider: local                   # 'local', 'openai', 'mistral'
  local:
    model: base                     # whisper.cpp model size
    language: ''                    # auto-detect
  openai:
    model: whisper-1
```

## Context Management

```yaml
context:
  engine: compressor                # 'compressor', 'truncation'

compression:
  enabled: true
  threshold: 0.5                    # Compress when context is 50% full
  target_ratio: 0.2                 # Compress down to 20%
  protect_last_n: 20                # Keep last N messages safe
```

## Browser Automation

```yaml
browser:
  inactivity_timeout: 120
  command_timeout: 30
  record_sessions: true
  allow_private_urls: true
  cloud_provider: local             # 'local', 'browserbase'
```

## Security

```yaml
security:
  redact_secrets: true              # Redact API keys in output
  tirith_enabled: true              # Command safety scanning
  tirith_path: tirith
  tirith_timeout: 5
  tirith_fail_open: true            # Allow commands if scanner fails

approvals:
  mode: manual                      # 'manual', 'auto', 'cron'
  timeout: 60                       # Approval timeout (seconds)
  cron_mode: deny                   # 'deny', 'approve' for cron jobs
```

## Platform Channels

### Telegram

```yaml
channels:
  telegram:
    enabled: true
    skills:
      - native-mcp

telegram:
  channel_prompts:
    -1001234567890: "You are in the engineering channel."
```

### Discord

```yaml
discord:
  require_mention: true
  free_response_channels: ''
  allowed_channels: ''
  auto_thread: true
  reactions: true
  channel_prompts:
    engineering: "You are in the engineering channel."
```

## Skills

```yaml
skills:
  external_dirs:
    - /path/to/custom/skills
```

## Cron

```yaml
cron:
  wrap_response: true
  max_parallel_jobs: '4'
```

## Logging

```yaml
logging:
  level: INFO                       # DEBUG, INFO, WARNING, ERROR
  max_size_mb: 5
  backup_count: 3
```

## Network

```yaml
network:
  force_ipv4: false                 # Force IPv4 for API calls
```

## Environment Variables (.env)

Stored in `~/.hermes/.env` — never committed to version control.

```bash
# Provider API keys
OPENROUTER_API_KEY=sk-or-...
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GITHUB_TOKEN=ghp_...

# Optional: Custom endpoints
OPENAI_BASE_URL=https://your-endpoint.com/v1

# Optional: Browser automation
BROWSERBASE_API_KEY=...
```

## Dashboard Theme

```yaml
dashboard:
  theme: mono                       # 'default', 'mono', 'dark', 'light'
```

## Config Schema (Advanced)

The dashboard exposes a dynamic schema at `/api/config/schema` that describes every field with types, options, tooltips, and categories. The web UI uses this to render the config editor automatically.
