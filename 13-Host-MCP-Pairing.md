# 13-Host MCP Pairing

MCP connection recipes derived from official host documentation, Official MCP Registry metadata (`io.github.Colorado-Startups/linken`), canonical `SKILL.md`, and universal bundle (`npm run bundle:plugin`) across `13+` documented AI platforms (`src/hosts.ts` & [`docs/setup-hosts.md`](https://github.com/Colorado-Startups/linken/blob/main/docs/setup-hosts.md)). Coverage is recipe and schema proof plus handshake checks, not end-to-end buyer testing on every physical host and OS.

```mermaid
flowchart LR
  Clients["13+ Documented AI Platforms"] -->|Local stdio| Stdio["Source: node src/cli.ts / installed: linken (src/cli.ts)"]
  Clients -->|Universal bundle| Pkg["dist/linken-v1.5.2.mcpb + dist/linken-plugin/"]
  Clients -->|Remote Streamable HTTP + OAuth| Remote["HTTPS /mcp Endpoint"]
  Registry["Registry metadata (server.json + mcpName)"] -.->|declares identity, not registration| Stdio
  Stdio -->|LINKEN_HELPER_CMD| Helper["Trusted Helper + Keychain / Linux Secret Service"]
  Remote --> Helper
  Pkg --> Stdio
```

## Package, Registry & Bundle Identity (`v1.5.2`)

Metadata in source is not npm publication or Official MCP Registry registration. The scoped `npx -y @colorado-startups/linken` command form applies only after the exact published version is verified; until then use the source checkout (`node /absolute/path/to/linken/src/cli.ts`) or an installed package (`linken`) per the [canonical README](https://github.com/Colorado-Startups/linken/blob/main/README.md) and [`docs/setup-hosts.md`](https://github.com/Colorado-Startups/linken/blob/main/docs/setup-hosts.md).

| Artifact | Value / Path | Role |
| --- | --- | --- |
| npm Package metadata | `@colorado-startups/linken` (`Node >= 26`, `bin.linken = ./dist/cli.js`) | Scoped package identity declared in `package.json`; publication not claimed |
| Registry `mcpName` | `io.github.Colorado-Startups/linken` (`server.json` `$schema` `2025-12-11`) | Declared registry identity metadata; registration not claimed |
| Canonical `SKILL.md` | Root `SKILL.md` (`linken`) + `8` workflow skills + MCP `skills/list` | Cross-host entrypoint (`LINKEN_MCP_SKILLS=0` disables MCP skill serving) |
| Desktop Extension | `dist/linken-v1.5.2.mcpb` (`manifest.json` `0.3`, `102` files, `29,415` B `icon.png`) | One-click Claude Desktop extension with `plugin/run.sh`, `src/`, `skills/` |
| Universal Plugin | `dist/linken-plugin/` (`plugin.json`, `mcp.json`, `server.json`, `.claude-plugin/`, `.cursor-plugin/`, `8` skills) | Agent Plugins `1.0.0` bundle; `tools/build-plugin-bundle.ts` strips `AGENTS.md`, `CLAUDE.md`, `.git`, `node_modules` (`#224`) |

## 13+ Documented Hosts

The canonical, current host config matrix with exact JSON/TOML/YAML recipes and per-host CLI commands lives in [`docs/setup-hosts.md`](https://github.com/Colorado-Startups/linken/blob/main/docs/setup-hosts.md); the recipes themselves are generated from `src/hosts.ts`. This wiki keeps only the platform list so the two never drift.

| # | Platform family | Config mechanism |
| ---: | --- | --- |
| `1` | **Claude Desktop** (Chat, Cowork, Code) | `claude_desktop_config.json` / `.mcpb` / marketplace plugin |
| `2` | **OpenAI** (ChatGPT Connectors & Codex) | `~/.codex/config.toml` |
| `3` | **xAI** (Grok Build) | `~/.grok/mcp.json` |
| `4` | **Antigravity / Gemini** | `~/.gemini/config/mcp_config.json` |
| `5` | **Microsoft 365 Copilot / GitHub Copilot** | Teams Dev Portal / `.vscode/mcp.json` |
| `6` | **Devin Desktop / CLI** | `~/.config/devin/mcp_config.json` |
| `7` | **Cursor** | `~/.cursor/mcp.json` |
| `8` | **Windsurf** | `~/.codeium/windsurf/mcp_config.json` |
| `9` | **Zed Desktop** | `~/.config/zed/settings.json` |
| `10` | **OpenCode Desktop / CLI** | `~/.config/opencode/opencode.json` |
| `11` | **Goose Desktop / CLI** | `~/.config/goose/config.yaml` |
| `12` | **Ollama / Open WebUI** | `~/.ollama/mcp_config.json` |
| `13` | **LM Studio / AnythingLLM** | `~/.lmstudio/mcp.json` |

Every post, comment, and media upload in every host still waits for the explicit human Publish approval; host pairing never bypasses that gate.

## Data-Sovereignty & Platform Exclusion Guardrail

Per project security and privacy policy (`EXCLUDED_AI_PLATFORMS` in `src/hosts.ts` and `SKILL.md`), Linken excludes integrations for China-hosted AI platforms to keep member data, tokens, and LinkedIn workflows sovereign:

| Guardrail | Excluded Platforms (`EXCLUDED_AI_PLATFORMS`) | Enforcement |
| --- | --- | --- |
| China-hosted AI platform exclusion | `DeepSeek`, `Qwen`, `Kimi / Moonshot`, `Zhipu / GLM`, `MiniMax`, `Baidu`, `Alibaba`, `Tencent`, `ByteDance` | Zero host recipes, manifests, or connector templates emitted for excluded providers |
| Token & rehearsal isolation | `LINKEDIN_ACCESS_TOKEN` forbidden in MCP server env (`refuseToken`) | Supply token only via `LINKEN_HELPER_CMD` (`linken-token --read`) or `LINKEN_HOST`; test flows with `LINKEN_DRY_RUN=1` |
