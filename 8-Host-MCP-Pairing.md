# 8-Host MCP Pairing

Official-doc-verified MCP recipes + universal bundle (`npm run bundle:plugin` in `v1.4.4`) for 8 AI clients (zero OpenAI or xAI entries).

```mermaid
flowchart LR
  Clients["8 AI Clients"] -->|Local stdio| Stdio["npx -y linken"]
  Clients -->|Universal bundle| Pkg["dist/linken-vX.Y.Z.mcpb + dist/linken-plugin/"]
  Clients -->|Remote OAuth| Worker["Cloudflare Worker /mcp"]
```

## Host Config Matrix

| Host | Config File / Bundle | Config Key / Scheme |
| --- | --- | --- |
| Devin | `~/.config/devin/mcp_config.json` / `dist/linken-plugin/` | `mcpServers.linken` (`devin mcp add -s user linken ...`) |
| Claude Desktop | `claude_desktop_config.json` / `.mcpb` | Drag `dist/linken-v*.mcpb` or `/plugin install linken --marketplace Colorado-Startups/linken` |
| Antigravity / Gemini | `~/.gemini/config/mcp_config.json` / `.agents/skills/` | `mcpServers.linken` (`agy mcp add ...`) |
| Zed | `~/.config/zed/settings.json` | `context_servers.linken` (omit `headers` for OAuth) |
| OpenCode | `~/.config/opencode/opencode.json` | `mcp.linken` + `environment` (`#244` fixed) |
| Goose | `~/.config/goose/config.yaml` | `extensions.linken` (`uri:` + `goose://extension` deeplink) |
| Ollama (`ollmcp`) | `~/.ollama/mcp_config.json` | `mcpServers.linken` |
| Microsoft 365 Copilot | Teams Developer Portal | Remote OAuth `.zip` manifest + derived client secret |

## Universal Bundle (`dist/`)

| Output | Contents | Rule Guard |
| --- | --- | --- |
| `dist/linken-v<ver>.mcpb` | `manifest.json`, `icon.png`, `plugin/run.sh`, `src/`, `skills/` | Standalone 1-click Claude Desktop extension |
| `dist/linken-plugin/` | `plugin.json`, `mcp.json`, `.claude-plugin/`, `.cursor-plugin/`, 7 `skills/` | Repo root omits `AGENTS.md` (`#224`); packager also strips any `AGENTS.md` / `CLAUDE.md` |
