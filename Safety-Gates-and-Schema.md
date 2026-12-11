# Safety Gates and Schema

No post, comment, or deletion reaches LinkedIn without an explicit human click on the exact text.

```mermaid
sequenceDiagram
  participant AI as AI Host
  participant MCP as Linken Server
  participant Gate as ApproveGate (trusted/)
  participant Human as Member
  AI->>MCP: post_publish(text)
  MCP->>Gate: SHA-256 Digest + Text Preview
  Gate->>Human: Native / Tauri Dialog
  Human-->>Gate: Click Publish (or Cancel)
  Gate->>LI: LinkedIn REST POST only on Publish
```

## Schema v3 SQLite Tables (`src/game.ts`)

| Table / Key | Purpose | Budget |
| --- | --- | --- |
| `game_profile` | Single hero class, XP, 4 stats, Hearts (`5`), Golden Hour timestamp | `O(1)` indexed lookup |
| `game_beacons` | URN-deduplicated published beacons & ISO week cadence | Indexed by `iso_week` |
| `game_quests` | 3 UTC daily quests (`daily_beacon`, `daily_engage`, `daily_ally`) | Keyed `(day, quest_id)` |
| `game_events` | Audited XP history (`post_publish`, `spar_win`, `outcome_logged`) | `< 1.5 ms` SQL transaction |

## LinkedIn ToS & Compliant API Boundaries

| Lane | Capability & Eligibility | Policy Verdict |
| --- | --- | --- |
| **Self-Serve API + `/rest/me` Fallback** | `GET /v2/userinfo` with strict `403` -> `GET /rest/me` (`r_basicprofile`) fallback, `POST /rest/posts`, image/PDF uploads via Human Publish Gate | **Allowed** (`openid`, `profile`, `w_member_social`, `r_basicprofile`) |
| **Community Management API (`analytics_sync`)** | Sole verified org app `Linken` (`264643829`, Dev Tier in review `2026-12-10`) for `memberCreatorPostAnalytics` (complete `IMPRESSION` + `COMMENT` + `REACTION` dedup), `memberFollowersCount`, and `/rest/connections` ([linken-pro#198](https://github.com/Colorado-Startups/linken-pro/issues/198)) | **Allowed** (org vetting + Standard Tier walkthrough) |
| **Local Export Ingestion** | User-downloaded `.zip` (`archive_load`) + Creator Analytics `.xlsx` ([linken-pro#197](https://github.com/Colorado-Startups/linken-pro/issues/197)) | **Allowed** (zero scraping; local files only) |
| **EEA/CH Portability API** | Optional `r_dma_portability_member` snapshot sync ([linken#248](https://github.com/Colorado-Startups/linken/issues/248)) | **Allowed in EEA/CH only** (US excluded) |
| **Chrome DOM Driving / Scraping** | Browser extensions reading, modifying, or auto-clicking `linkedin.com` | **PROHIBITED** (UA Section 8.2 & Prohibited Extensions) |
