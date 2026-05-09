# VestigiumOcean

Ocean depth mechanics, tidal events, and ocean-specific mob behaviour.

---

## Ocean Depth System

`OceanDepthManager` applies pressure effects to players based on their depth below sea level (y=63):

| Depth Below Sea Level | Effect |
|---|---|
| 0–30 | None |
| 31–60 | Subtle particle shimmer, slightly reduced visibility |
| 61–100 | Mining Fatigue I, increased mob aggro range |
| 100+ | Mining Fatigue II, periodic Darkness pulses |

Depth is checked on `PlayerMoveEvent` (only when y changes). No repeating task needed.

---

## Tidal Events

`TidalEventManager` subscribes to `TidalChangeEvent` (EventBus, fired by SeasonAPI every real-world hour) and triggers world effects based on the new tidal phase. No repeating task — all reactions are one-shot.

### Tidal Phase Effects

| Phase | Named Stage | Effect |
|---|---|---|
| 3 | SURGE | Random horizontal velocity push (0.3–0.6) for ocean surface players; SPLASH particle stream along push direction; actionbar message |
| 4 | Shoulder | Atmospheric flavor message |
| 5 | HIGH_TIDE | Strength I (20 s) for ocean players; `highTideActive` flag set → OceanMobManager spawns a second mob at +25% chance |
| 6 | Shoulder | Atmospheric message; `highTideActive` flag cleared |
| 9 | NEAP | Calm atmosphere + soft underwater sound; `PlayerFishEvent` awards 1–2 bonus prismarine shards per catch in ocean biomes while phase 9 is active |
| 11 | LOW_TIDE | Haste I (20 s) for underwater ocean players; `lowTideActive` flag set → OceanMobManager cancels 20% of natural ocean spawns |

`highTideActive` and `lowTideActive` are volatile booleans on `TidalEventManager`, cleared on the next phase transition away from their respective peaks.

---

## Ocean Mob Variants

Five rare variants of naturally-spawning ocean mobs. All tagged via PDC `vestigium:ocean_mob_variant`.

Biome context uses `isOceanContext()` which also catches mobs spawning in cave biomes directly beneath an ocean floor (checks the surface biome at Y=62 as fallback).

| Variant ID | Base Mob | Chance | Behaviour |
|---|---|---|---|
| `abyssal_guardian` | Guardian | 1% | +75% HP; applies Mining Fatigue II on hit; drops 4 prismarine crystals |
| `brine_drowned` | Drowned | 2% | Applies Slowness II on hit; drops 2 prismarine shards |
| `lurking_elder` | Elder Guardian | 5% | +100% HP; applies Blindness to all players within 20 blocks on spawn; drops Heart of the Sea; +8 omen on kill |
| `phantom_squid` | Squid | 2% | Applies Blindness (2s) to the player who hits it; drops 2 glowstone dust |
| `dolphin_pod_leader` | Dolphin | 10% | When struck by a player, grants Speed II to all dolphins within 15 blocks for 10 seconds |
