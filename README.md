# compilr.dev Development Container

```
      \|/
    ╭══════════╮     ___  ___  _ __ ___  _ __ (_) |_ __
    ║'  ▐▌  ▐▌ │    / __|/ _ \| '_ ` _ \| '_ \| | | '__|
    ║          │   | (__| (_) | | | | | | |_) | | | |
    ╰─═──────═─╯    \___|\___/|_| |_| |_| .__/|_|_|_|
      \________\                        | | .dev
                                        |_| DevContainer
```

> Pre-configured dev container for [Claude Code](https://claude.ai/code) with Node.js 22, zsh, and security-hardened networking.

[![Open in VS Code](https://img.shields.io/badge/Open%20in-VS%20Code-blue?logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/compilr-dev/devcontainer)

## What's Included

| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | 22 LTS | JavaScript/TypeScript runtime |
| **Claude Code** | latest | AI coding assistant |
| **zsh** + Powerlevel10k | latest | Shell with rich prompt |
| **git-delta** | 0.18.2 | Better git diffs |
| **GitHub CLI** (`gh`) | latest | GitHub from the terminal |
| **ripgrep** (`rg`) | latest | Fast code search |
| **fzf** | latest | Fuzzy finder |
| **Docker CLI** | latest | Container management (via host socket) |
| **nano** + **vim** | latest | Terminal editors |

## Quick Start

### Option 1: VS Code Dev Containers

1. Install [VS Code](https://code.visualstudio.com/) + [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
2. Clone this repo (or copy `.devcontainer/` to your project)
3. Open in VS Code → "Reopen in Container"
4. Run `claude` in the terminal

### Option 2: Docker Compose / CLI

```bash
# Clone
git clone https://github.com/compilr-dev/devcontainer.git
cd devcontainer

# Build and run
docker build -t compilr-devcontainer .devcontainer/
docker run -it --name compilr-dev \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  -v $(pwd):/workspace \
  -v /var/run/docker.sock:/var/run/docker.sock \
  compilr-devcontainer zsh
```

### Option 3: GitHub Codespaces

Click the green "Code" button on this repo → "Codespaces" → "Create codespace".

## Configuration

### `devcontainer.json`

Key settings:
- **Node.js 22** with 4GB max heap (`NODE_OPTIONS`)
- **zsh** as default shell
- **VS Code extensions:** ESLint, Prettier, GitLens
- **Persistent volumes:** bash history + Claude config survive container rebuilds
- **Docker socket mount:** access host Docker from inside the container

### Network Firewall (Optional)

The container includes a firewall script that restricts outbound traffic to only known services:

```bash
# Enable the firewall (optional — off by default)
sudo /usr/local/bin/init-firewall.sh
```

**Allowed destinations:**
- GitHub (API, web, git)
- npm registry
- Anthropic API (Claude)
- Local network (Docker host)
- DNS

Everything else is dropped. Edit `init-firewall.sh` to add your own domains.

To enable the firewall automatically on container start, change `postCreateCommand` in `devcontainer.json`:

```json
"postCreateCommand": "sudo /usr/local/bin/init-firewall.sh"
```

### Customization

**Add your own domains to the firewall:**

Edit `.devcontainer/init-firewall.sh` — add domains to the `for domain in ...` loop:

```bash
for domain in \
    "registry.npmjs.org" \
    "api.anthropic.com" \
    "your-api.example.com" \   # ← add here
    "sentry.io"; do
```

**Change Node.js version:**

Edit the `FROM` line in `Dockerfile`:
```dockerfile
FROM node:20  # or node:18, node:22, etc.
```

**Change Claude Code version:**

Edit in `devcontainer.json`:
```json
"CLAUDE_CODE_VERSION": "1.0.0"  # or "latest"
```

## Related

- [compilr.dev Desktop](https://github.com/compilr-dev/desktop) — Desktop app with GUI
- [compilr.dev CLI](https://github.com/compilr-dev/cli) — Terminal-based AI assistant
- [Claude Code docs](https://claude.ai/code) — Official Claude Code documentation

## License

[FSL-1.1-MIT](https://fsl.software/) — Functional Source License. Converts to MIT after 2 years.
