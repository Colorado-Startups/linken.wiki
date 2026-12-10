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
|---|---|---|
| `game_profile` | Single hero class, XP, 4 stats, Hearts (`5`), Golden Hour timestamp | `O(1)` indexed lookup |
| `game_beacons` | URN-deduplicated published beacons & ISO week cadence | Indexed by `iso_week` |
| `game_quests` | 3 UTC daily quests (`daily_beacon`, `daily_engage`, `daily_ally`) | Keyed `(day, quest_id)` |
| `game_events` | Audited XP history (`post_publish`, `spar_win`, `outcome_logged`) | `< 1.5 ms` SQL transaction |
