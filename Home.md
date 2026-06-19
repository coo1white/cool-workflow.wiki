# Cool Workflow Wiki

## Quick Start

```bash
npm install -g cool-workflow
cw -q "What are the main risks here?"
```

One command. CW auto-detects your repo and agent. Live streaming output included.

**Pick an agent:**

```bash
cw -q "..." -claude      # Claude
cw -q "..." -codex       # Codex
cw -q "..." -deepseek    # DeepSeek
```

## Commands

| Command | Does |
|---|---|
| `cw -q "question" [-claude\|-codex\|-deepseek]` | Full auto architecture review |
| `cw version` | Show version |
| `cw update` | Update to latest release |
| `cw doctor` | Check setup |
| `cw fix` | Show fix commands |
| `cw demo tamper` | Prove trust checks work (30s) |

## How It Works

CW is a TypeScript control-plane with zero runtime deps. It delegates work to YOUR
AI agent — it never runs a model itself. Every step is recorded, hash-chained, and
tamper-evident.

```text
ask simple -> run simple -> verify simple -> resume simple
```

## Learn More

- [README](https://github.com/coo1white/cool-workflow#readme)
- [npm](https://www.npmjs.com/package/cool-workflow)
- [Issues](https://github.com/coo1white/cool-workflow/issues)
