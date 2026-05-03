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

`TidalEventManager` subscribes to `TidalChangeEvent` (EventBus, fired by SeasonAPI every real-world hour) and triggers world effects based on the new tidal phase.

### Tidal Phase Effects

| Phase | Effect |
|---|---|
| HIGH_TIDE | Ocean biome mob spawns +25%; beach/coastal structures can flood |
| LOW_TIDE | Exposes hidden ocean floor chests; sea creature spawns –20% |
| SURGE | Tidal Surge event: water current particles, player velocity pushed |
| NEAP | Calm water; ocean ambient sounds muted; bonus fishing drops |

Events are one-shot reactions to `TidalChangeEvent` — no repeating task required.

---

## Ocean Mob Manager

`OceanMobManager` applies ocean biome spawn modifiers:

| Mob | Variant | Chance | Change |
|---|---|---|---|
| Drowned | Tide-Touched | 3% | Drops nautilus shell (in addition to standard Drowned drops) |
| Guardian | Ancient | 1% | +40% HP, drops sponge and prismarine crystal |
| Squid | Phantom Squid | 2% | Applies Blindness on ink attack |
| Dolphin | Pack Leader | 10% | Calls nearby dolphins when attacked; gives pack Speed II |

All variants are tagged via PDC `vestigium:ocean_variant` for cross-module identification.
