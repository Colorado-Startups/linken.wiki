# 13-Host MCP Pairing

Official-doc-verified MCP connection recipes, Official MCP Registry metadata (`io.github.Colorado-Startups/linken`), canonical `SKILL.md`, and universal bundle (`npm run bundle:plugin`) across `13+` verified AI platforms (`src/hosts.ts` & `docs/setup-hosts.md`).

```mermaid
flowchart LR
  Clients["13+ Verified AI Platforms"] -->|Local stdio| Stdio["npx -y @colorado-startups/linken (src/cli.ts)"]
  Clients -->|Universal bundle| Pkg["dist/linken-v1.5.1.mcpb + dist/linken-plugin/"]
  Clients -->|Remote Streamable HTTP + OAuth| Remote["HTTPS /mcp Endpoint"]
  Registry["Official MCP Registry (server.json + mcpName)"] -.->|verifies| Stdio
  Stdio -->|LINKEN_HELPER_CMD| Helper["Trusted Helper + Keychain / Linux Secret Service"]
  Remote --> Helper
  Pkg --> Stdio
```

## Package, Registry & Bundle Identity (`v1.5.1`)

| Artifact | Value / Path | Role |
| --- | --- | --- |
| npm Package | `@colorado-startups/linken` (`Node >= 26`, `bin.linken = ./dist/cli.js`) | Scoped npm package and `npx` stdio entrypoint |
| Registry `mcpName` | `io.github.Colorado-Startups/linken` (`server.json` `$schema` `2025-12-11`) | Verifies npm ownership for the Official MCP Registry |
| Canonical `SKILL.md` | Root `SKILL.md` (`linken`) + `8` workflow skills + MCP `skills/list` | Cross-host entrypoint (`LINKEN_MCP_SKILLS=0` disables MCP skill serving) |
| Desktop Extension | `dist/linken-v1.5.1.mcpb` (`manifest.json` `0.3`, `102` files, `29,415` B `icon.png`) | One-click Claude Desktop extension with `plugin/run.sh`, `src/`, `skills/` |
| Universal Plugin | `dist/linken-plugin/` (`plugin.json`, `mcp.json`, `server.json`, `.claude-plugin/`, `.cursor-plugin/`, `8` skills) | Agent Plugins `1.0.0` bundle; `tools/build-plugin-bundle.ts` strips `AGENTS.md`, `CLAUDE.md`, `.git`, `node_modules` (`#224`) |

## 13-Platform Host Config Matrix (`src/hosts.ts`)

| # | Platform | Config Path / Bundle | Config Key / CLI / Scheme | Skills Discovery |
| ---: | --- | --- | --- | --- |
| `1` | **Claude Desktop** (Chat, Cowork, Code) | `claude_desktop_config.json` / `.mcp.json` / `dist/linken-v1.5.1.mcpb` | `mcpServers.linken`, Custom Connector OAuth, or `/plugin install linken --marketplace Colorado-Startups/linken` | Plugin skills + MCP `skills/list` |
| `2` | **OpenAI** (ChatGPT Connectors & Codex CLI/Desktop) | `~/.codex/config.toml` | `mcp_servers.linken` (`codex mcp add linken -- npx -y @colorado-startups/linken`) or ChatGPT Apps & Connectors | `.agents/skills/` + MCP `skills/list` |
| `3` | **xAI** (Grok Build) | `~/.grok/mcp.json` | `mcpServers.linken` (`grok mcp add linken -- npx -y @colorado-startups/linken`) | MCP `skills/list` + `.agents/skills/` |
| `4` | **Antigravity / Gemini** | `~/.gemini/config/mcp_config.json` | `mcpServers.linken` (`agy mcp add linken -- npx -y @colorado-startups/linken`) | Auto-discovers `.agents/skills/linken-*/SKILL.md` |
| `5` | **Microsoft 365 Copilot / GitHub Copilot** | Teams Dev Portal `.zip` / `.vscode/mcp.json` | Remote OAuth + derived secret or `mcpServers.linken` stdio | MCP `skills/list` + manifest instructions |
| `6` | **Devin Desktop / CLI** | `~/.config/devin/mcp_config.json` | `mcpServers.linken` (`devin mcp add -s user linken -- npx -y @colorado-startups/linken`) | MCP `skills/list` + `.agents/skills/` |
| `7` | **Cursor** | `~/.cursor/mcp.json` / `.cursor-plugin/plugin.json` | `mcpServers.linken` (`npx -y @colorado-startups/linken`) or plugin manifest | `.cursor-plugin/plugin.json` + `.agents/skills/` |
| `8` | **Windsurf** | `~/.codeium/windsurf/mcp_config.json` | `mcpServers.linken` (`serverUrl` for remote Streamable HTTP) | MCP `skills/list` + `.agents/skills/` |
| `9` | **Zed Desktop** | `~/.config/zed/settings.json` | `context_servers.linken` (omit `headers` for remote OAuth) | MCP `skills/list` + `.agents/skills/` |
| `10` | **OpenCode Desktop / CLI** | `~/.config/opencode/opencode.json` | `mcp.linken` + `environment` (never `env`, `#244` fixed) | Auto-discovers `.agents/skills/linken-*/SKILL.md` |
| `11` | **Goose Desktop / CLI** | `~/.config/goose/config.yaml` | `extensions.linken` (`uri:` + `goose://extension?url=...&type=streamable_http&id=linken&name=Linken`) | `.agents/skills/` + MCP `skills/list` |
| `12` | **Ollama / Open WebUI** | `~/.ollama/mcp_config.json` / Open WebUI External Tools | `mcpServers.linken` (`ollmcp mcp add linken -- npx -y @colorado-startups/linken`) or `mcpo` HTTP | `.agents/skills/` + MCP `skills/list` |
| `13` | **LM Studio / AnythingLLM** | `~/.lmstudio/mcp.json` / `anythingllm_mcp_servers.json` | `mcpServers.linken` (local GGUF / MLX open-weight inference) | MCP `skills/list` + local agent skills |

## Data-Sovereignty & Platform Exclusion Guardrail

Per project security and privacy policy (`EXCLUDED_AI_PLATFORMS` in `src/hosts.ts` and `SKILL.md`), Linken excludes integrations for China-hosted AI platforms to keep member data, tokens, and LinkedIn workflows sovereign:

| Guardrail | Excluded Platforms (`EXCLUDED_AI_PLATFORMS`) | Enforcement |
| --- | --- | --- |
| China-hosted AI platform exclusion | `DeepSeek`, `Qwen`, `Kimi / Moonshot`, `Zhipu / GLM`, `MiniMax`, `Baidu`, `Alibaba`, `Tencent`, `ByteDance` | Zero host recipes, manifests, or connector templates emitted for excluded providers |
| Token & rehearsal isolation | `LINKEDIN_ACCESS_TOKEN` forbidden in MCP server env (`refuseToken`) | Supply token only via `LINKEN_HELPER_CMD` (`linken-token --read`) or `LINKEN_HOST`; test flows with `LINKEN_DRY_RUN=1` |
