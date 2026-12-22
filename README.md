# Easy MCP (Custom Fork)

**Let web AI clients safely read, search, edit, and inspect your local project folder over MCP.**

Easy MCP is a zero-dependency Node.js server that connects local folders on your machine to **Claude Web**, **ChatGPT**, **Gemini Web**, **Gemini CLI**, or **Antigravity** using the official Model Context Protocol (Streamable HTTP `/mcp` + legacy SSE `/sse`). It runs a local-only web dashboard (`http://127.0.0.1:9494`) where you control folder access, inspect every tool call live, and undo edits in one click.

> Forked from [`doc-shashank/easy-mcp`](https://github.com/doc-shashank/easy-mcp) with image inspection (`read_image`) and restart-safe MCP session persistence.

## What This Fork Adds

- **`read_image` tool (zero npm deps, zero API keys)**
  - Inspect PNG, JPEG, WebP, GIF, and BMP files inside your project folder with magic-byte validation, Folder Jail, and Secret Guard.
  - Returns standard MCP `ImageContent` by default, plus an opt-in `as_text_base64: true` mode that encodes compact WebP previews via local Python/Pillow for text-only MCP bridges (such as Gemini).
  - Supports normalized `crop` (`[x, y, w, h]`), 2 to 4 image `paths` stitched into a single labeled contact-sheet grid, and a 10-entry LRU cache.
- **Persistent MCP sessions across restarts**
  - Saves active Streamable HTTP session metadata to `~/.easy-mcp/mcp-sessions.json` (`0600` permissions, atomic temp-file writes), scoped per workspace.
  - Web AI clients no longer drop into `404 Session not found` after a server restart, while still honoring idle TTLs, `DELETE /mcp`, Clear Sessions, and token rotation.

## Quickstart (3 Steps)

Requires **Node.js 18+** (optional: Python 3 + Pillow for compact WebP resize/crop/grid in `read_image`).

### 1. Clone and start Easy MCP

```bash
git clone https://github.com/AbdullahMohieldin/easy-mcp.git
cd easy-mcp
node easy-mcp.js /path/to/your/project
```

On Windows, you can also double-click `easy-mcp.bat`.

### 2. Copy the MCP URL from the Dashboard

Easy MCP opens `http://127.0.0.1:9494/` automatically. Pick your project folder and copy the **MCP Link** (OAuth 2.1 URL or instant URL + token).

### 3. Connect Your AI Client

Paste the MCP URL into the custom MCP connector in **Claude Web**, **ChatGPT**, **Gemini Web**, **Gemini CLI**, or **Antigravity**, and approve the connection in the local dashboard.

## Core Features

- **Safe by default:** Folder Jail is **ON**, Secret Guard (`.env`, private keys, credentials) is **ON**, and arbitrary Shell is **OFF**.
- **40 profile-aware MCP tools:** File read/write/edit, image inspection (`read_image`), search, git, web fetch, plus `read_batch` and atomic `batch` with unified 1-click Undo.
- **Multi-workspace & `@alias` multi-root mounts:** Run isolated workspaces (`/mcp` and `/w/ws_<id>/mcp`) from one server and mount extra folders with optional per-root Read-Only locks.
- **Tool Call Profiles:** Structured `shell: false` workflows for C#/.NET, Rust/Cargo, Node.js/TS, Python, and CLI Sandbox, switchable live from the dashboard.
- **Flexible tunnels:** Cloudflare Quick Tunnel (free, zero account), Tailscale Funnel (stable URL across restarts), or `--no-tunnel` (local-only).
- **Local-only dashboard:** Real-time SSE tool feed, inline diffs, 1-click Undo/Revert, live console, and background job viewer on `127.0.0.1:9494`.

> **Security note:** Easy MCP does not ship with a Linux container sandbox. If you enable arbitrary Shell, commands execute directly in your local shell. Prefer Tool Call Profiles or Allowlisted Presets when possible.

## Reference Documentation

- [Tools Reference (`docs/TOOLS.md`)](docs/TOOLS.md) — full tool catalog, annotations, batching, and editing capabilities.
- [Profiles, CLI Sandbox & Dashboard (`docs/PROFILES.md`)](docs/PROFILES.md) — ecosystem profiles, 3-mode CLI runner, and dashboard controls.
- [Security Model (`docs/SECURITY.md`)](docs/SECURITY.md) — OAuth 2.1 scopes, Folder Jail, Secret Guard, and SSRF protection.
- [CLI Options (`docs/CLI_OPTIONS.md`)](docs/CLI_OPTIONS.md) — command-line flags and configuration files.

## License

MIT License. Upstream project: [`doc-shashank/easy-mcp`](https://github.com/doc-shashank/easy-mcp). See [LICENSE](LICENSE).
