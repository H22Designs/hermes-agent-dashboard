# Installation Guide

## Prerequisites

- **Python 3.11+** (3.12 recommended)
- **Node.js 20+** and npm (for frontend development only)
- **pip** or **uv** package manager
- **A supported OS**: Linux (Debian/Ubuntu/Fedora/Arch), macOS 13+, or WSL2

## Option 1: Install via pip (Recommended)

```bash
pip install hermes-agent
```

After installation, the `hermes` CLI is available globally:

```bash
hermes --version
# hermes 0.10.0
```

## Option 2: Install from Source

```bash
# Clone the repository
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -e .

# Or with uv (faster)
uv pip install -e .
```

## Option 3: Docker

```bash
docker pull nousresearch/hermes-agent:latest
docker run -p 9119:9119 -v ~/.hermes:/root/.hermes nousresearch/hermes-agent:latest hermes dashboard
```

## First-Time Setup

After installation, run the interactive setup wizard:

```bash
hermes setup
```

This will guide you through:

1. **Provider selection** — choose your AI provider (Nous Portal, OpenRouter, OpenAI, Anthropic, etc.)
2. **API key configuration** — enter credentials for your chosen provider
3. **Model selection** — pick a default model from the provider's catalog
4. **Optional features** — configure TTS, STT, browser automation, etc.

### Provider-Specific Setup

#### Nous Portal (Recommended — Free Tier Available)

```bash
hermes model
# Select "nous" → opens browser for OAuth login
# Select your model (e.g., xiaomi/mimo-v2-pro — free)
```

No API key needed — uses OAuth device flow authentication.

#### OpenRouter

```bash
export OPENROUTER_API_KEY="sk-or-..."
hermes model
# Select "openrouter" → choose model
```

#### OpenAI

```bash
export OPENAI_API_KEY="sk-..."
hermes model
# Select "openai" → choose model
```

#### Anthropic

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
hermes model
# Select "anthropic" → choose model
```

## Starting the Dashboard

```bash
hermes dashboard
```

Default address: `http://127.0.0.1:9119`

Options:
```bash
hermes dashboard --host 0.0.0.0        # Listen on all interfaces
hermes dashboard --port 8080           # Custom port
hermes dashboard --host 0.0.0.0 --port 8080  # Both
```

## Verifying the Installation

```bash
# Check that the dashboard is running
curl -s http://127.0.0.1:9119/api/status | python3 -m json.tool

# Expected output:
# {
#     "status": "ok",
#     "version": "0.10.0",
#     ...
# }
```

## Frontend Development Setup

If you want to modify the dashboard UI:

```bash
cd hermes-agent/web

# Install dependencies
npm install

# Start dev server with hot reload
npm run dev
# → http://localhost:5173 (proxies API to :9119)

# Build for production
npm run build
# → outputs to ../hermes_cli/web_dist/
```

### Frontend Tech Stack

| Package                  | Version | Purpose                  |
|--------------------------|---------|--------------------------|
| react                    | 19.x    | UI framework             |
| vite                     | 7.x     | Build tool               |
| typescript               | 5.9     | Type safety              |
| tailwindcss              | 4.x     | Utility-first CSS        |
| react-router-dom         | 7.x     | Client-side routing      |
| @nous-research/ui        | latest  | Shared component library |
| lucide-react             | latest  | Icons                    |
| recharts                 | latest  | Charts                   |
| @hello-pangea/dnd        | latest  | Drag and drop            |

## Troubleshooting

### Port already in use

```bash
# Find what's using port 9119
ss -tlnp | grep 9119

# Kill it or use a different port
hermes dashboard --port 9120
```

### Permission denied on .hermes directory

```bash
chmod 700 ~/.hermes
chmod 600 ~/.hermes/config.yaml ~/.hermes/.env
```

### OAuth login not opening browser

Copy the URL printed in the terminal and open it manually in your browser.

### Dashboard shows no models

Run `hermes model` to reconfigure your provider and model selection.

### Frontend build fails

```bash
cd web
rm -rf node_modules package-lock.json
npm install
npm run build
```
