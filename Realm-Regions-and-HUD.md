# Realm Regions and HUD

Seven sunlit floating islands map daily LinkedIn creator actions into RPG progression under a strict `< 5 ms` CPU budget.

```mermaid
flowchart TB
  Hero["Hero Linken"] --> Forge["1. Founder's Forge (Drafts & Hooks)"]
  Hero --> Square["2. Public Square (Publish Gate)"]
  Hero --> Allies["3. Bridge of Allies (Warm Network)"]
  Hero --> Ravine["4. Troll's Ravine (Comment Combat)"]
  Hero --> Inbox["5. Whispering Inbox (DMs & Triage)"]
  Hero --> Citadel["6. Guild Citadel (30k Cap & Pace)"]
  Hero --> Beacon["7. Top Voice Lighthouse (Outcomes)"]
```

## HUD Tech & Art Contract

| Layer | Constraint | Implementation |
|---|---|---|
| Canvas Overworld | `0` `innerHTML`, real PNG art + optional small UI icons | `ui/map.js` (`hitTargets` pill boxes + pointer drag tilt) |
| DOM Rendering | `0` `innerHTML` | `ui/dom.js` (`createElement` + `textContent` only) |
| Tactile 3D Art | Diorama miniatures | `docs/linken.jpg` + `ui/assets/{art,meshy}/*.png` |
| Audio Synth | `0` external files | `ui/audio.js` muteable Web Audio synth FX |
| Viewports | `0px` horizontal overflow | Tested across `1440px`, `1280px`, `375px` (`minmax(0, 1fr)`) |
