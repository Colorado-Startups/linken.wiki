# Linken Wiki (`v1.5.1`)

Local-first LinkedIn MCP server (`38` tools, `8` skills, `13+` AI platforms) and sunlit 3-Adventure 3D HUD framed as **The Lightbringer's Realm** (`$0` Apache-2.0 Linux & macOS OSS behind an explicit human Publish gate).

```mermaid
flowchart LR
  Hosts["13+ AI Hosts (stdio / .mcpb / HTTP OAuth)"] -->|MCP + skills/list| Server["Linken v1.5.1 (src/server.ts + src/company.ts + src/notifications.ts)"]
  Server -->|SQLite WAL| DB["Schema v3 (src/state.ts + src/game.ts)"]
  Server -->|Loopback 127.0.0.1:4173| HUD["3-Adventure 3D HUD (100/100/100/100 Lighthouse)"]
  Server -->|LINKEN_GATES + Pace Caps| Helper["Trusted Helper (trusted/linken-linkedin.mjs)"]
  Store["macOS Keychain / Linux Secret Service or 600 Token"] -->|stdin pipe| Helper
  Helper -->|osascript / zenity / kdialog / dev-tty| Gate{"Human Publish Gate"}
  Gate -->|explicit Publish| API["LinkedIn REST API"]
```

## `v1.5.1` Architecture & KPI Snapshot

| Dimension | `v1.5.1` Verified Metric (`692e833`) | Details |
| --- | --- | --- |
| **MCP Tools & Skills** | `38` tools & `8` workflow skills | `30` core/game/analytics + `5` Company Page (`linken-company`) + `3` Notifications Watch tools |
| **Verified AI Hosts** | `13+` platforms + Registry ID | `@colorado-startups/linken`, `io.github.Colorado-Startups/linken`, `dist/linken-v1.5.1.mcpb` |
| **Free Linux & macOS OSS** | `$0` Apache-2.0 (`./install.sh`) | Secret Service (`secret-tool`) / `chmod 600` XDG + `zenity` / `kdialog` / `/dev/tty` gate |
| **3-Adventure 3D HUD** | Personal, Company, Group & Watch | `100/100/100/100` Lighthouse (`PR #276`, `#278`), `534 KB` (`546,980` B) across `12` WebP sprites |
| **Runtime & CPU Budget** | Node `>= 26` native `.ts` (`< 5 ms`) | Zero-build `src/*.ts`, `< 1.5 ms` SQLite WAL transactions, `< 3 MB` Worker asset ceiling |

## Navigation

| Page | Covers |
| --- | --- |
| [[Realm Regions and HUD|Realm-Regions-and-HUD]] | 3-Adventure Hub (Personal Profile, Company Page `API`+`Guided`, Group Citadel + Weekly Threads), `100/100/100/100` Lighthouse, `534 KB` WebP sprites |
| [[Top Voice and Outcome Radar|Top-Voice-and-Outcome-Radar]] | 6 editorial pillars (`< 1 ms`), `analytics_sync` Outcome Ledger, `company_analytics_sync` KPIs |
| [[13 Host MCP Pairing|13-Host-MCP-Pairing]] | All 13 verified AI platforms, `server.json`, `SKILL.md`, `dist/linken-v1.5.1.mcpb`, China-hosted exclusion guardrail |
| [[Lightbringer Codex and Arena|Lightbringer-Codex-and-Arena]] | 5-boss Troll Combat matrix (`.webp`), 6 60-second Codex guides, Group Elf/Troll & Weekly Threads rhythm |
| [[Safety Gates and Schema|Safety-Gates-and-Schema]] | macOS + Linux (`zenity`/`kdialog`/`/dev/tty`) Human Publish Gate, Keychain & Secret Service isolation, Schema v3 |
| [[Ecosystem Alignment|Ecosystem-Alignment]] | `v1.5.1` shipped alignment (`#269` closed via `#277`; Notifications Watch `#278`), TypeScript `81%+` footprint, Apache-2.0 OSS |

## 38 MCP Tools Across 8 Workflow Skills

| Skill | Tools (`38` total) | Role |
| --- | --- | --- |
| `linken-post` (`4`) | `linken_status`, `post_analyze`, `post_publish`, `comment_create` | Draft scoring, media upload, gated personal posts & comments |
| `linken-inbox` (`4`) | `archive_load`, `inbox_next`, `reply_open`, `inbox_mark` | Local `.zip` export ingestion & inbox thread triage |
| `linken-replies` (`8`) | `replies_sync`, `replies_add`, `replies_next`, `replies_mark`, `comment_analyze`, `notifications_add`, `notifications_next`, `notifications_mark` | Comment queue sync, Golden Hour replies & Notifications Watch (`+10 XP` done) |
| `linken-cleanup` (`6`) | `connections_list`, `connections_mark`, `connections_next`, `connections_check`, `connections_summary`, `connections_check_list` | Live-profile-verified connection pruning & cap checks |
| `linken-grow` (`2`) | `people_suggest`, `people_mark` | Warm mission-aligned allies from local `Connections.csv` & `messages.csv` |
| `linken-groups` (`3`) | `groups_list`, `groups_check`, `groups_mark` | Local-card Elf/Troll join request & member hygiene within pace caps |
| `linken-company` (`5`) | `company_list`, `company_draft_analyze`, `company_post_publish`, `company_comments_next`, `company_analytics_sync` | Company Page management in Terms-safe `Guided` or gated `API` mode |
| `linken-play` (`6`) | `game_state`, `game_quests`, `game_topvoice`, `game_guide`, `game_act`, `analytics_sync` | Lightbringer RPG state, quests, Codex guides, Top Voice radar & creator sync |

## Release Scoreboard

| Version | Commit | Focus |
| --- | --- | --- |
| `v1.5.1` | `692e833` | Notifications Watch (`notifications_{add,next,mark}`, `+10 XP` on `done`, HUD `Watch` queue, `38` tools, `#278`, `#279`) |
| `v1.5.0` | `463b786` | `534 KB` WebP sprites (`#277`), 3-Adventure 3D HUD (`100/100/100/100` Lighthouse, `#276`), Adventure 1 HUD (`#275`), UI TS + gated routes (`#274`), `linken-company` 35 tools / 8 skills (`#273`), 13+ MCP hosts & `server.json` (`#272`), Free Linux OSS (`#271`) |
| `v1.4.4` | `2bf1f49` | Lifetime `IMPRESSION` + `COMMENT` + `REACTION` dedup guard & URN validation (`#259`) |
| `v1.4.3` | `434b1e3` | Universal `.mcpb` / Agent Plugins `1.0.0` packager (`#256`), `/rest/me` `403` fallback + `analytics_sync` (`#257`) |
| `v1.4.2` | `2047e1c` | `Config.mediaStat` Worker seam (`#255`) |
| `v1.4.1` | `d97ffeb` | Restored Linken hero, tactile 3D diorama bosses/islands, minimal-text HUD |
| `v1.4.0` | `f81f534` | Schema v3 RPG engine, Top Voice Radar, Codex, 5 game MCP tools, L6 HUD |

## Open Backlog & [Project Board #9](https://github.com/orgs/Colorado-Startups/projects/9) (`P0 -> P2`)

| Priority | Item | Type | Next Step |
| :---: | --- | :---: | --- |
| `P0` | Publish `@colorado-startups/linken` `v1.5.1` (`npm` + Official MCP Registry) | Feature | Owner interactive `npm publish --access public` (`colorado-startups` org) + `mcp-publisher publish` |
| `P1` | Issue [`#280`](https://github.com/Colorado-Startups/linken/issues/280) (Watch `commentUrn` + Pagination) | Bug | Include `kind + actor + text` for `commentUrn`/`replyUrn` keys and `offset` paging beyond `20` items |
| `P1` | `v1.6`: Local Snapshot Diff & Unfollow Watcher | Feature | Compare `Connections.csv` / pasted follower snapshots locally with zero scraping |
| `P2` | Issue [`#248`](https://github.com/Colorado-Startups/linken/issues/248) (`r_dma_portability_member`) | Enhancement | Optional EEA & Switzerland Member Data Portability API sync (`#268`, `#269` shipped in `v1.5.0`) |
