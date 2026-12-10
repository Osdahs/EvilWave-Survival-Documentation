# EvilWave — Official Game Documentation

[![Play EvilWave](https://img.shields.io/badge/Play-evilwave.xyz-5aff5a)](https://evilwave.xyz/) [![Documentation](https://img.shields.io/badge/Docs-Official-5aff5a)](https://evilwave.xyz/info/) [![Platform](https://img.shields.io/badge/Platform-Web-303830)](https://evilwave.xyz/)

**EvilWave** is a retro pixel-art browser survival game by Vidokl. Move a small green character through an arena, avoid hazards and survive timed waves. The game emphasizes movement rather than attacking enemies. It includes a campaign, a bonus finale, a custom wave editor and a community publishing system.

- [Play the game](https://evilwave.xyz/)
- [Official information](https://evilwave.xyz/info/)
- [GitHub documentation](https://osdahs.github.io/EvilWave-Survival-Documentation/)

## Contents

- [Gameplay](#gameplay)
- [Enemy encyclopedia](#enemy-encyclopedia)
- [Advanced editor parameters](#advanced-editor-parameters)
- [Missile](#missile)
- [Wave editor](#wave-editor)
- [Accounts and community](#accounts-and-community)
- [Campaign reference](#campaign-reference)
- [FAQ](#faq)

## Gameplay

The canvas is 260 × 260 pixels, with a retro green console aesthetic, scanlines, pixel sprites and synthesized sound effects. The layout adapts to portrait and landscape screens. Drag the on-screen joystick with touch or a pointer to move and start the wave. Each ordinary wave lasts 22 seconds of active play; survive until the timer ends. Collisions with hazards cause defeat unless protection applies. The campaign contains 20 numbered waves and a bonus finale named THE END. Cleared waves and the next unlocked wave are selectable; progress is stored locally. The editor and community controls become available after campaign progress. English is the default language; Russian and Simplified Chinese are selectable and the choice is saved locally.

The client contains three pickup effects: Shield (temporary protection), Slow (hazard movement multiplier 0.35), and Magnet (attracts pickups). Each effect lasts four seconds. **Important:** the supplied build contains pickup rendering and collection logic but no identified pickup creation call, so these effects are not advertised as currently obtainable in ordinary play.

## Enemy encyclopedia

There are 18 selectable types: 11 standard types and seven configurable types. Names below are the editor identifiers.

| Type | Behavior |
|---|---|
| `bouncer` | Moves in a straight line and reflects at arena boundaries. |
| `chaser` | Continuously follows the player. |
| `shooter` | Stationary enemy near an edge; fires aimed projectiles, normally every 1.6 seconds. |
| `bomber` | Bounces two or three times before bursting into projectiles. |
| `jumper` | Charges, then jumps toward a predicted player position; charge 0.4 s, jump 0.16 s. |
| `tongue` | Aims and extends a tether, then moves along it. |
| `guard` | Emits six radial projectiles every two seconds after its initial delay. |
| `laser` | Warns for 1.2 s and activates for 0.5 s; balances horizontal and vertical active beams and avoids nearby duplicates where possible. |
| `snake` | Bouncing segmented enemy with a trailing path and four collision segments. |
| `splitter` | Splits into two smaller enemies on boundary collisions, up to two generations. |
| `wall` | Sweeping wall with a passage and a warning phase. |
| `custom-wall` | Configurable wall sequence. |
| `zigzag` | Wall sequence with a changing passage position. |
| `double-gate` | Paired gates with configurable axis and delay. |
| `elevator` | Configurable wall flow, alternating by default. |
| `crosshair` | Crossing wall patterns with independently positioned passages. |
| `heart` | Heart-shaped visual cutout formed by wall segments; not a guaranteed safe passage. |
| `missile` | Straight-moving rocket sprite with a trailing stream of red game projectiles. |

## Advanced editor parameters

The following parameters apply to the six configurable wall patterns, not to Missile. Values are normalized by the client.

| Parameter | Range / options | Default |
|---|---|---|
| `duration` | 0–22 s | 0; zigzag/elevator 4.55 |
| `interval` | 0.05–5 s | 0.65 |
| `gap` | 10–70% | 25 |
| `speed` | 1–250% | 100 |
| `warn` | 0–3 s | 0.5 |
| `side` | 0 left, 1 right, 2 top, 3 bottom | 2 |
| `axis` | 0 left/right, 1 top/bottom | 0 |
| `mode` | 0 abrupt, 1 linear, 2 sine, 3 mirrored, 4 sawtooth | 1 |
| `cycles` | 1–50 round trips | 1 |
| `edge` | 0 legacy center, 1 edge-to-edge | 0 |
| `seed` | 0–999999; zero means random | 0 |
| `flip` | 0 no, 1 yes | 0 |
| `flow` | 0 one side, 1 alternating, 2 opposing pairs, 3 switch halfway | 0; elevator 1 |
| `random` | 0 fixed, 1 random | 0; double-gate 1 |
| `pos` | 0–100% | 50; zigzag 10 |
| `end` | 0–100% | 90 |
| `y` | 0–100% | 50 |
| `delay` | 0–3 s | 0 |

Type-specific fields (in addition to duration, interval, gap, speed and warn):

| Type | Fields |
|---|---|
| Heart | side, pos |
| Custom-wall | side, flow, random, pos, delay, seed |
| Zigzag | side, mode, flip, pos, end, cycles, edge |
| Double-gate | axis, random, pos, delay, seed |
| Elevator | side, flow, random, pos, delay, seed |
| Crosshair | pos, y, delay |

The editor previews patterns and can warn when a sequence extends beyond the wave duration. A duration of zero still creates an initial wall. Legacy `n` values can be converted into duration using `(n - 1) × interval`.

## Missile

Missile is available in the custom enemy selector. It has a separate settings dialog with animated preview, Reset, Save and Cancel. It travels across the arena and disappears after leaving it. Its red trail is a gameplay hazard rather than merely decoration. The rocket has a dedicated synthesized flight sound. Density zero disables trail emission. The trail alternates between two angular offsets; particles have no fixed lifetime in this build but are removed when leaving the arena or on wave reset.

| Field | Range / options | Default |
|---|---|---|
| `side` | 0 left, 1 right, 2 top, 3 bottom, 4 random | 4 |
| `random` | 0 fixed, 1 random | 1 |
| `pos` | 0–100% | 50 |
| `speed` | 25–300% | 100 |
| `bulletSpeed` | 10–250% | 100 |
| `density` | 0–200% | 100 |
| `interval` | 0.08–2 s | 0.08 |
| `spread` | 0–60° | 25 |

These are game-only parameters. Effective trail interval is `interval × 100 / density` when density is positive. There are no editable lifetime or bullets-per-burst fields in the current settings dialog, despite unused localization strings for them. Missile is not used in the supplied official campaign. Server acceptance of Missile publications has not been independently verified.

## Wave editor

Open the pencil icon, create or select a custom wave, enter a name and add enemy entries. BASE entries appear immediately; SPAWNS entries use a normalized time from 0 to 1 (0.5 means 11 seconds into a 22-second wave). Each entry specifies a type and count. Configurable enemies have additional settings. The enemy picker displays pixel icons. Preview without the player, replay, pause and return to the editor; use Play to attempt the wave. Copy and Paste transfer wave arrays as JSON. The name input accepts Latin letters, digits and spaces, up to 80 characters, and flags inappropriate names. Delete actions ask for confirmation.

Example import:

```json
[
  {"name":"FIRST TEST","base":[{"type":"bouncer","count":1}],"spawns":[{"at":0.5,"type":"chaser","count":1}]}
]
```

Import requires a nonempty array. Missing base/spawns become empty arrays, unknown types fall back to bouncer, counts are normalized to at least one, and spawn time is clamped to 0–1. Advanced settings are normalized to their supported ranges. A wave can be tested locally; clearing the current revision is required for publication.

## Accounts and community

Registration uses an email, a six-digit verification code, nickname and password (8–128 characters). Existing users can log in and log out. The profile displays the nickname and received likes. The client supports local drafts, account wave loading, saving, revision-aware verification, publishing, updating and unpublishing. Editing a verified wave requires clearing the changed revision again before publishing. The community browser lists published waves, authors, likes and dislikes, and allows playing community content. A repeated vote can be removed; voting and publishing use the online service. Offline and loading states are displayed. The refresh button updates likes rather than restarting the game. Server-side limits, moderation rules and live availability are not established by this client-only review.

## Campaign reference

The following schedule is extracted from the supplied build. Times are seconds from the start of active play; BASE means immediate. Counts are entry counts, not necessarily the total number of objects produced by configurable patterns. Configuration values are listed exactly as stored in the campaign; omitted fields use defaults. The original spelling SPLITER is retained.

### 1. BOUNCERS

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 1 | — |
| 3.30 s | bouncer | 1 | — |
| 9.90 s | bouncer | 1 | — |
| 16.50 s | bouncer | 1 | — |

### 2. CHASER

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 2 | — |
| 6.60 s | chaser | 1 | — |
| 11.00 s | bouncer | 1 | — |
| 15.40 s | bouncer | 1 | — |

### 3. SHOOTER

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 1 | — |
| 5.50 s | shooter | 1 | — |
| 11.00 s | chaser | 1 | — |
| 16.50 s | bouncer | 1 | — |

### 4. BOMBERS

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 1 | — |
| 3.30 s | bomber | 1 | — |
| 8.80 s | bomber | 2 | — |
| 13.20 s | bomber | 1 | — |
| 17.60 s | bomber | 1 | — |

### 5. JUMPER

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 1 | — |
| 4.40 s | jumper | 1 | — |
| 8.80 s | shooter | 1 | — |
| 13.20 s | shooter | 1 | — |

### 6. GUARD

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 2 | — |
| 4.40 s | guard | 1 | — |
| 11.00 s | shooter | 1 | — |
| 15.40 s | jumper | 1 | — |

### 7. TONGUE

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 1 | — |
| BASE | shooter | 1 | — |
| 4.40 s | tongue | 1 | — |
| 11.00 s | bomber | 1 | — |
| 15.40 s | bomber | 1 | — |

### 8. LASER

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 2 | — |
| 2.20 s | laser | 1 | — |
| 4.40 s | shooter | 1 | — |
| 6.60 s | laser | 1 | — |
| 11.00 s | laser | 1 | — |
| 11.00 s | guard | 1 | — |
| 15.40 s | laser | 1 | — |
| 19.80 s | laser | 1 | — |

### 9. ON THE RUN

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | chaser | 1 | — |
| BASE | shooter | 2 | — |
| 4.40 s | jumper | 1 | — |
| 8.80 s | tongue | 1 | — |
| 13.20 s | shooter | 1 | — |
| 17.60 s | tongue | 1 | — |

### 10. BOUNCER FLOOD

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 3 | — |
| 4.40 s | bouncer | 2 | — |
| 8.80 s | bouncer | 1 | — |
| 13.20 s | bouncer | 2 | — |
| 17.60 s | bouncer | 1 | — |

### 11. BOMBER CHAOS

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bomber | 2 | — |
| 2.20 s | bomber | 1 | — |
| 4.40 s | bomber | 1 | — |
| 6.60 s | bomber | 1 | — |
| 8.80 s | bomber | 2 | — |
| 11.00 s | bomber | 2 | — |
| 13.20 s | bomber | 2 | — |
| 15.40 s | bomber | 2 | — |
| 17.60 s | bomber | 2 | — |
| 19.80 s | bomber | 1 | — |

### 12. SPIDER DANCE

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | tongue | 2 | — |
| 4.40 s | tongue | 1 | — |
| 8.80 s | tongue | 2 | — |
| 13.20 s | tongue | 2 | — |
| 17.60 s | tongue | 3 | — |

### 13. SHOOTER PARTY

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | shooter | 2 | — |
| 4.40 s | shooter | 2 | — |
| 11.00 s | shooter | 2 | — |
| 15.40 s | shooter | 2 | — |

### 14. BIG LASER

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | bouncer | 2 | — |
| BASE | guard | 1 | — |
| 0.22 s | laser | 1 | — |
| 0.88 s | laser | 1 | — |
| 1.54 s | laser | 1 | — |
| 2.20 s | laser | 1 | — |
| 2.86 s | laser | 1 | — |
| 3.52 s | laser | 1 | — |
| 4.18 s | laser | 1 | — |
| 4.84 s | laser | 1 | — |
| 5.50 s | laser | 1 | — |
| 6.16 s | laser | 1 | — |
| 6.82 s | laser | 1 | — |
| 7.48 s | laser | 1 | — |
| 8.14 s | laser | 1 | — |
| 8.80 s | laser | 1 | — |
| 9.46 s | laser | 1 | — |
| 10.12 s | laser | 1 | — |
| 10.78 s | laser | 1 | — |
| 11.44 s | laser | 1 | — |
| 12.10 s | laser | 1 | — |
| 12.76 s | laser | 1 | — |
| 13.42 s | laser | 1 | — |
| 14.08 s | laser | 1 | — |
| 14.74 s | laser | 1 | — |
| 15.40 s | laser | 1 | — |
| 16.06 s | laser | 1 | — |
| 16.72 s | laser | 1 | — |
| 17.38 s | laser | 1 | — |
| 18.04 s | laser | 1 | — |
| 18.70 s | laser | 1 | — |
| 19.36 s | laser | 1 | — |
| 20.02 s | laser | 1 | — |
| 20.68 s | laser | 1 | — |
| 21.34 s | laser | 1 | — |

### 15. GATES

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | guard | 1 | — |
| BASE | shooter | 1 | — |
| 4.40 s | guard | 1 | — |
| 8.80 s | shooter | 2 | — |
| 13.20 s | guard | 2 | — |
| 17.60 s | guard | 1 | — |

### 16. SNAKE

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | guard | 2 | — |
| BASE | shooter | 1 | — |
| 2.20 s | chaser | 1 | — |
| 2.86 s | laser | 1 | — |
| 6.60 s | snake | 1 | — |
| 7.26 s | laser | 1 | — |
| 7.92 s | laser | 1 | — |
| 8.58 s | laser | 1 | — |
| 11.00 s | snake | 1 | — |
| 14.30 s | laser | 1 | — |
| 14.96 s | laser | 1 | — |
| 15.62 s | laser | 1 | — |
| 18.70 s | laser | 1 | — |
| 19.36 s | laser | 1 | — |
| 20.02 s | laser | 1 | — |

### 17. SPLITER

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | splitter | 1 | — |
| 4.40 s | splitter | 1 | — |
| 8.80 s | splitter | 1 | — |
| 13.20 s | splitter | 1 | — |
| 17.60 s | splitter | 1 | — |

### 18. WALL

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | guard | 1 | — |
| BASE | splitter | 1 | — |
| 2.20 s | custom-wall | 1 | side=2, flow=0, random=0, pos=50, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=1.5 |
| 4.40 s | bouncer | 1 | — |
| 6.60 s | double-gate | 1 | axis=0, random=1, pos=50, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=1 |
| 8.80 s | tongue | 1 | — |
| 11.00 s | wall | 1 | — |
| 13.20 s | guard | 1 | — |
| 15.40 s | wall | 1 | — |
| 17.60 s | double-gate | 1 | axis=0, random=1, pos=50, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 19.80 s | custom-wall | 1 | side=2, flow=0, random=0, pos=50, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |

### 19. MEMORY

| Time | Type | Count | Configuration |
|---|---|---:|---|
| 0.22 s | custom-wall | 1 | side=2, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 1.10 s | custom-wall | 1 | side=1, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 2.20 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 3.30 s | custom-wall | 1 | side=0, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 4.40 s | custom-wall | 1 | side=2, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 5.06 s | custom-wall | 1 | side=1, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 5.72 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 6.38 s | custom-wall | 1 | side=0, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 7.70 s | double-gate | 1 | — |
| 7.70 s | laser | 1 | — |
| 8.80 s | double-gate | 1 | axis=1, random=0, pos=50, delay=0, seed=0, duration=12, interval=1, gap=25, speed=100, warn=0.6 |
| 8.80 s | laser | 1 | — |
| 8.80 s | guard | 2 | — |
| 9.46 s | laser | 1 | — |
| 10.12 s | laser | 1 | — |
| 10.78 s | laser | 1 | — |
| 11.44 s | laser | 1 | — |
| 12.10 s | laser | 1 | — |
| 12.76 s | laser | 1 | — |
| 13.42 s | laser | 1 | — |
| 14.08 s | laser | 1 | — |
| 14.74 s | laser | 1 | — |
| 15.40 s | laser | 1 | — |
| 16.06 s | laser | 1 | — |
| 16.72 s | laser | 1 | — |
| 17.38 s | laser | 1 | — |
| 18.04 s | laser | 1 | — |
| 18.70 s | laser | 1 | — |
| 19.36 s | laser | 1 | — |
| 20.02 s | laser | 1 | — |
| 20.68 s | laser | 1 | — |
| 21.34 s | laser | 1 | — |

### 20. WAVE

| Time | Type | Count | Configuration |
|---|---|---:|---|
| BASE | laser | 1 | — |
| 0.66 s | laser | 1 | — |
| 1.32 s | laser | 1 | — |
| 1.98 s | laser | 1 | — |
| 2.64 s | laser | 1 | — |
| 3.30 s | laser | 1 | — |
| 3.96 s | laser | 1 | — |
| 4.40 s | custom-wall | 1 | side=0, flow=0, random=0, pos=60, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.2 |
| 4.40 s | custom-wall | 1 | side=1, flow=0, random=0, pos=60, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.1 |
| 4.62 s | laser | 1 | — |
| 5.06 s | custom-wall | 1 | side=0, flow=0, random=0, pos=40, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.1 |
| 5.06 s | custom-wall | 1 | side=1, flow=0, random=0, pos=40, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.1 |
| 5.28 s | laser | 1 | — |
| 5.50 s | double-gate | 1 | axis=0, random=0, pos=50, delay=0, seed=0, duration=1.5, interval=0.4, gap=25, speed=100, warn=0.5 |
| 5.94 s | laser | 1 | — |
| 6.60 s | double-gate | 1 | axis=0, random=0, pos=60, delay=0, seed=0, duration=1.5, interval=0.4, gap=25, speed=100, warn=0.5 |
| 6.60 s | laser | 1 | — |
| 7.26 s | laser | 1 | — |
| 7.70 s | double-gate | 1 | axis=0, random=0, pos=70, delay=0, seed=0, duration=1.5, interval=0.4, gap=25, speed=100, warn=0.5 |
| 7.92 s | laser | 1 | — |
| 8.58 s | laser | 1 | — |
| 8.80 s | double-gate | 1 | axis=0, random=0, pos=80, delay=0, seed=0, duration=1.5, interval=0.4, gap=25, speed=100, warn=0.5 |
| 9.24 s | laser | 1 | — |
| 9.90 s | double-gate | 1 | axis=0, random=0, pos=90, delay=0, seed=0, duration=2, interval=0.2, gap=25, speed=100, warn=0.1 |
| 9.90 s | laser | 1 | — |
| 12.10 s | zigzag | 1 | side=3, mode=3, flip=0, pos=10, end=100, cycles=2, edge=1, duration=10, interval=0.15, gap=25, speed=100, warn=0.5 |
| 13.20 s | laser | 1 | — |
| 13.20 s | jumper | 1 | — |
| 13.20 s | bouncer | 2 | — |
| 13.86 s | laser | 1 | — |
| 14.52 s | laser | 1 | — |
| 15.18 s | laser | 1 | — |
| 15.84 s | laser | 1 | — |
| 16.50 s | laser | 1 | — |
| 17.16 s | laser | 1 | — |
| 17.82 s | laser | 1 | — |
| 18.48 s | laser | 1 | — |
| 19.14 s | laser | 1 | — |
| 19.80 s | laser | 1 | — |
| 20.46 s | laser | 1 | — |
| 21.12 s | laser | 1 | — |
| 21.78 s | laser | 1 | — |

### Bonus. THE END

| Time | Type | Count | Configuration |
|---|---|---:|---|
| 0.22 s | heart | 1 | side=2, pos=50, duration=21, interval=0.5, gap=25, speed=7.4, warn=0.5 |
| 2.20 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=150, warn=0.5 |
| 6.60 s | custom-wall | 1 | side=3, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=125, warn=0.5 |
| 8.80 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=100, warn=0.5 |
| 11.00 s | custom-wall | 1 | side=3, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=90, warn=0.5 |
| 13.20 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=80, warn=0.5 |
| 14.30 s | custom-wall | 1 | side=3, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=70, warn=0.5 |
| 15.40 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=50, warn=0.5 |
| 16.50 s | custom-wall | 1 | side=3, flow=0, random=0, pos=80, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=30, warn=0.5 |
| 17.60 s | custom-wall | 1 | side=3, flow=0, random=0, pos=20, delay=0, seed=0, duration=0, interval=0.65, gap=25, speed=10, warn=0.5 |

## FAQ

**Do I need to install anything?** No; the game runs in a browser.

**Do I need an account?** The campaign is local; account features are used for online publishing and synchronization.

**Can I attack enemies?** The player controls movement, not a weapon.

**Why is a wave locked?** Campaign progress unlocks waves sequentially.

**Why can I not publish?** Check account status, connectivity, name validity and whether the current wave revision has been cleared.

**Is the game open source?** This documentation describes public-facing behavior. No source-code license is asserted here.

**What happens at the end?** THE END uses a heart motif and a closing sequence with a death count, a breakdown of tracked standard hazards and a retry prompt. The client also contains a special zero-death message.

## About this reference

Source: supplied EvilWave MISSILE online HTML build, static client analysis. No version number was supplied. This reference does not claim live server verification or exhaustive browser playtesting. Campaign data and editor ranges were extracted from the build, not inferred from the older documentation. Official author credit: Vidokl.
