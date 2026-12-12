# Linken Wiki (`v1.4.4`)

Local-first LinkedIn companion framed as **The Lightbringer's Realm** (`30` MCP tools, `7` skills, sunlit Canvas 3D HUD + universal `.mcpb` / Agent Plugins 1.0.0 bundle).

```mermaid
flowchart LR
  Host["8 AI Hosts (MCP / .mcpb)"] -->|stdio or /mcp| Server["Linken Server (src/server.ts)"]
  Server -->|SQLite WAL| DB["Schema v3 (src/game.ts)"]
  Server -->|Static Local UI| HUD["Sunlit Canvas 3D HUD"]
  Server -->|ApproveGate| Gate["Human Publish Gate"]
  Gate -->|explicit Publish| LI["LinkedIn API (/v2/userinfo or /rest/me)"]
```

## Navigation

| Page | Covers |
| --- | --- |
| [[Realm Regions and HUD]] | 7 islands, 6 mini-games, 3D diorama art (`hero-linken.png`, `ui/assets/{art,meshy}`) |
| [[Top Voice and Outcome Radar]] | 6 editorial pillars, Dwell/Save scorer, `analytics_sync` Outcome Ledger |
| [[8 Host MCP Pairing]] | Verified configs + universal `.mcpb` / Agent Plugins 1.0.0 across 8 hosts |
| [[Lightbringer Codex and Arena]] | 6 60-second guides and 5-boss Troll Combat matrix |
| [[Safety Gates and Schema]] | Human Publish Gate, Keychain isolation, Schema v3 tables, LinkedIn ToS boundaries |
| [[Ecosystem Alignment|Ecosystem-Alignment]] | Free Linux OSS, 13-surface MCP (`server.json`), lifted AI rules, TS 100% ([`#269`](https://github.com/Colorado-Startups/linken/issues/269)) |

## Release Scoreboard

| Version | Commit | Focus |
| --- | --- | --- |
| `v1.4.0` | `f81f534` | Schema v3 RPG engine, Top Voice Radar, Codex, 5 game MCP tools, L6 HUD |
| `v1.4.1` | `d97ffeb` | Restored Linken hero, tactile 3D diorama bosses/islands, minimal-text HUD |
| `v1.4.2` | `2047e1c` | `Config.mediaStat` Worker seam (`#255`) |
| `v1.4.3` | `434b1e3` | Universal `.mcpb` / Agent Plugins 1.0.0 packager (`#256`), `/rest/me` `403` fallback + `analytics_sync` 30th tool (`#257`) |
| `v1.4.4` | `2bf1f49` | Complete lifetime `IMPRESSION` + `COMMENT` + `REACTION` dedup guard & URN validation (`#259`) |

## Next Session Pickup (`main` `3f72429`)

| Priority | Item | State |
| --- | --- | --- |
| `1` | Open PR [`#268`](https://github.com/Colorado-Startups/linken/pull/268) (Dependabot Actions bump) | All checks green; ready for head-SHA review & squash-merge |
| `2` | Issue [`#248`](https://github.com/Colorado-Startups/linken/issues/248) (`r_dma_portability_member`) | Sole remaining open feature (EEA & Switzerland members only) |
| `3` | Issue [`#269`](https://github.com/Colorado-Startups/linken/issues/269) ([Ecosystem Alignment](Ecosystem-Alignment)) | Unify 13-surface MCP + `server.json` + TS 100% (`Board #9`) |
