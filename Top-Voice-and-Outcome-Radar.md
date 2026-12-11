# Top Voice and Outcome Radar

Tracks the 6 official signals LinkedIn Editorial evaluates without scraping or vanity automation, synced live via `analytics_sync` (`v1.4.4`).

```mermaid
flowchart LR
  Drafts["Post Scores & Dwell"] --> Radar["6-Pillar Top Voice Radar"]
  Arena["Thread Depth & Composure"] --> Radar
  Sync["analytics_sync (v1.4.4: shares & ugcPosts)"] --> Ledger["Outcome Ledger (URN dedup)"]
  Ledger --> Radar
  Profile["Headline / Bio Coherence"] --> Radar
  Radar --> Action["Single Top Best Move"]
```

## 6 Editorial Pillars

| Pillar | Source Signal | Target Rhythm |
| --- | --- | --- |
| Original Voice | Low AI-filler & em-dash score (`analyzePostDraft`) | Ready (`>= 75`) |
| Niche Authority | Mission keyword fit (`mission.json`) | Concrete proof & numbers |
| Sustainable Cadence | Weekly Cadence Flame (`2` to `4` beacons/wk) | Rest days never punish streak |
| Conversation Depth | Early comment replies inside 90m Golden Hour | Non-generic follow-up questions |
| Trust & Composure | Zero Heart traps (`pace_warning`, `troll_bait_trap`) + complete metric dedup (`analytics_sync`) | Fact-grounded dry wit |
| Profile Coherence | `auditProfileCoherence` match over headline + About | Clear builder positioning |
