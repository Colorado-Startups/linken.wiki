# Lightbringer Codex and Arena

Turn-based Troll Arena combat protects member Hearts (`5/5` max) while teaching calm public replies.

```mermaid
flowchart TB
  Comment["Incoming Comment"] --> Analyze["comment_analyze + knownFacts"]
  Analyze --> Boss["5 Boss Archetypes"]
  Boss -->|Safe Card| Win["Disarm / Mute (+XP)"]
  Boss -->|Bait Clapback Trap| Loss["-1 Heart Damage"]
  Ally["Rogue Ally Scout (Golden Hour)"] -->|Amplify| Heal["+1 Heart Healed"]
```

## 5 Boss Archetypes

| Archetype | Portrait | Weak-Point Strategy | Trap Risk |
|---|---|---|---|
| Link-Drop Goblin | `boss-goblin.png` | Mute & Archive (`-100 HP`) | Public clapback (`-1 Heart`) |
| Rage-Bait Ogre | `boss-ogre.png` | Dry Wit Pivot (`-65 HP`) | Defensive insults (`-1 Heart`) |
| Well-Actually Golem | `boss-golem.png` | Cite 1 source + question (`-65 HP`) | Unverified jabs (`-1 Heart`) |
| Fake-Stat Phantom | `boss-phantom.png` | Request primary source (`-65 HP`) | Calling scam blindly (`-1 Heart`) |
| Rogue Ally Scout | `boss-ally.png` | Amplify inside Golden Hour (`+1 Heart`) | Ignoring warm threads |

## 6 Codex Guides (`60s` each)

`lightbringers_code`, `hooks_and_saves`, `slaying_trolls`, `warm_allies`, `safe_pace_terms`, `pairing_ai_companion`.
