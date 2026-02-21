# CitrineOS OpenClaw Assistant

Manage CitrineOS through natural language using [OpenClaw](https://openclaw.ai).

## Quick Start

### 1. Install OpenClaw

**Linux / macOS:**

```bash
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard
```

**Windows (PowerShell):**

```powershell
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -NoOnboard
```

> **Note:** On Windows, Node.js 22+ is required. Install via [nodejs.org](https://nodejs.org/) or `winget install OpenJS.NodeJS.LTS`.

### 2. Configure LLM

```bash
openclaw plugins enable qwen-portal-auth
openclaw models auth login --provider qwen-portal --set-default
```

### 3. Install CitrineOS Skill

```bash
npm i -g clawhub
clawhub install citrineos-assistant
```

### 4. Start the Gateway and open UI for chatting

```powershell
# Windows (openclaw is a .ps1 script, so use powershell -Command)
Start-Process powershell -ArgumentList "-NoExit","-Command","openclaw gateway" -WindowStyle Normal; Start-Sleep -Seconds 3; Start-Process "http://127.0.0.1:18789/?token=$(openclaw config get gateway.auth.token --raw)"
```

```bash
# Linux
openclaw gateway & sleep 3 && xdg-open "http://127.0.0.1:18789/?token=$(openclaw config get gateway.auth.token --raw)"

# macOS
openclaw gateway & sleep 3 && open "http://127.0.0.1:18789/?token=$(openclaw config get gateway.auth.token --raw)"
```

> **First run:** If the token is empty, run `openclaw doctor --generate-gateway-token` before step 4.

## What You Can Ask

- "Install CitrineOS"
- "I want to deploy to the cloud"
- "Check system status"
- "List charging stations"
- "Start a transaction"

## Requirements

- Node.js ≥ 22
- LLM: Ollama (local) or Qwen (cloud) provider
- Docker (for running CitrineOS; the assistant can guide installation)
