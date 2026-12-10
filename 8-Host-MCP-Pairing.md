# 8-Host MCP Pairing

Official-doc-verified MCP configurations for 8 supported AI clients (zero OpenAI or xAI entries).

```mermaid
flowchart LR
  Clients["8 AI Clients"] -->|Local stdio| Stdio["npx -y linken"]
  Clients -->|Remote OAuth| Worker["Cloudflare Worker /mcp"]
```

## Host Config Matrix

| Host | Config File | Config Key / Scheme |
|---|---|---|
| Devin | `~/.config/devin/mcp_config.json` | `mcpServers.linken` (`devin mcp add -s user linken ...`) |
| Claude Desktop | `claude_desktop_config.json` | `mcpServers.linken` or `/plugin install` |
| Antigravity / Gemini | `~/.gemini/config/mcp_config.json` | `mcpServers.linken` (`agy mcp add ...`) |
| Zed | `~/.config/zed/settings.json` | `context_servers.linken` (no static headers on OAuth) |
| OpenCode | `~/.config/opencode/opencode.json` | `mcp.linken` + `environment` (`#244` tracked) |
| Goose | `~/.config/goose/config.yaml` | `extensions.linken` (`uri:` + `goose://extension` deeplink) |
| Ollama (`ollmcp`) | `~/.ollama/mcp_config.json` | `mcpServers.linken` |
| Microsoft 365 Copilot | Teams Developer Portal | Remote OAuth `.zip` manifest + derived client secret |
