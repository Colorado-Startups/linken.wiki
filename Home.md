# Linken Wiki (`v1.4.1`)

Local-first LinkedIn companion framed as **The Lightbringer's Realm** (Switch 2 sunlit 3D diorama HUD + MCP server).

```mermaid
flowchart LR
  Host["8 AI Hosts (MCP)"] -->|stdio or /mcp| Server["Linken Server (src/server.ts)"]
  Server -->|SQLite WAL| DB["Schema v3 (src/game.ts)"]
  Server -->|Static Local UI| HUD["Sunlit Canvas 3D HUD"]
  Server -->|ApproveGate| Gate["Human Publish Gate"]
  Gate -->|explicit Publish| LI["LinkedIn API"]
```

## Navigation

| Page | Covers |
|---|---|
| [[Realm Regions and HUD]] | 7 islands, 6 mini-games, 3D diorama art (`docs/linken.jpg`, `ui/assets/art`) |
| [[Top Voice and Outcome Radar]] | 6 editorial pillars, Dwell/Save scorer, Outcome Ledger |
| [[8 Host MCP Pairing]] | Verified configs for 8 hosts (`OpenCode`, `Goose`, `Zed`, `Devin`, `Claude`, `Antigravity`, `Ollama`, `M365`) |
| [[Lightbringer Codex and Arena]] | 6 60-second guides and 5-boss Troll Combat matrix |
| [[Safety Gates and Schema]] | Human Publish Gate, Keychain secret isolation, Schema v3 tables |

## Release Scoreboard

| Version | Commit | Focus |
|---|---|---|
| `v1.4.0` | `f81f534` | Schema v3 RPG engine, Top Voice Radar, Codex, 5 game MCP tools, L6 HUD |
| `v1.4.1` | `d97ffeb` | Restored Linken hero, tactile 3D diorama bosses/islands, minimal-text HUD |
