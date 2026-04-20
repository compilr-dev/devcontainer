# compilr.dev Devcontainer

```
      \|/
    ╭══════════╮     ___  ___  _ __ ___  _ __ (_) |_ __
    ║'  ▐▌  ▐▌ │    / __|/ _ \| '_ ` _ \| '_ \| | | '__|
    ║          │   | (__| (_) | | | | | | |_) | | | |
    ╰─═──────═─╯    \___|\___/|_| |_| |_| .__/|_|_|_|
      \________\                        | | .dev
                                        |_| DevContainer
```

> Development container for the [compilr.dev CLI](https://github.com/compilr-dev/cli) — ready to code in seconds.

[![License: FSL-1.1-MIT](https://img.shields.io/badge/License-FSL--1.1--MIT-blue.svg)](https://fsl.software/)

## What's Included

| Tool | Purpose |
|------|---------|
| **Node.js 22** | JavaScript/TypeScript runtime |
| **@compilr-dev/cli** | AI-powered coding assistant |
| **zsh** + Powerlevel10k | Shell with rich prompt |
| **git-delta** | Better git diffs |
| **GitHub CLI** (`gh`) | GitHub from the terminal |
| **ripgrep** (`rg`) | Fast code search |
| **fzf** | Fuzzy finder |
| **nano** + **vim** | Terminal editors |

## Quick Start

### VS Code / Cursor

1. Clone this repo (or copy `.devcontainer/` into your project)
2. Open in VS Code/Cursor
3. When prompted, click **"Reopen in Container"**
4. Run `compilr` in the terminal

### GitHub Codespaces

Click **Code** → **Codespaces** → **Create codespace** on this repo.

### Docker CLI

```bash
git clone https://github.com/compilr-dev/devcontainer.git
cd devcontainer
docker build -t compilr-devcontainer .devcontainer/
docker run -it --cap-add=NET_ADMIN --cap-add=NET_RAW \
  -v $(pwd):/workspace compilr-devcontainer zsh
```

## Network Firewall

The container includes a firewall that restricts outbound traffic to only known services. It runs automatically on container start.

### Allowed Destinations

| Service | Purpose |
|---------|---------|
| GitHub | Git operations, API |
| npm registry | Package installs |
| compilr.dev | CLI authentication |
| Claude (Anthropic) | LLM provider |
| OpenAI | LLM provider |
| Gemini (Google) | LLM provider |
| Together AI | LLM provider |
| Groq | LLM provider |
| Fireworks AI | LLM provider |
| Perplexity | LLM provider |
| OpenRouter | LLM provider |
| Ollama | Local (localhost — no firewall needed) |

All other outbound traffic is blocked. Edit `init-firewall.sh` to add your own domains.

## Configuration

Set your LLM provider API key:

```bash
export ANTHROPIC_API_KEY=sk-ant-...    # Claude
export OPENAI_API_KEY=sk-...           # OpenAI
export GOOGLE_API_KEY=...              # Gemini
```

Or use Ollama for fully local, free inference (no API key needed).

## Related

- **[compilr.dev CLI](https://github.com/compilr-dev/cli)** — Terminal-based AI assistant
- **[compilr.dev Desktop](https://github.com/compilr-dev/desktop)** — Desktop app with GUI
- **[compilr.dev](https://compilr.dev)** — Website

## License

[FSL-1.1-MIT](https://fsl.software/) — Functional Source License. Converts to MIT after 2 years per version.
