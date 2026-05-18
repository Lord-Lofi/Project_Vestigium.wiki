# VestigiumOcean

Ocean depth mechanics, tidal events, and ocean-specific mob behaviour.

---

## Drowned Civilization

`DrownedCivilizationManager` — a 4-tier underwater site system representing the remnants of a pre-flood civilization. Sites are admin-registered; NPCs are placed manually inside each site.

### Site Tiers

| Tier | Radius | Discovery Response | Fragment |
|---|---|---|---|
| 1 | 32 | Atmospheric message + CONDUIT_AMBIENT sound | `drowned_civ_tier1_{id}` |
| 2 | 48 | "The architecture deepens" + BUBBLE_COLUMN_UP particles | `drowned_civ_tier2_{id}` |
| 3 | 64 | "The bioluminescence responds" + DRIPPING_WATER particles; triggers Archive Recognition check | `drowned_civ_tier3_{id}` |
| 4 | 80 | Locked until T4 access granted by admin; then "The seam yields. You were expected." + END_ROD particles | `drowned_civ_tier4_{id}` |

The lore fragment serves as the first-visit guard — `hasFragment()` returns immediately once granted.

### Archive Recognition

When a player discovers their first Tier 3 site, the system cross-checks their lore fragment progress:
- `deep_archive_alpha` fragment count > 0 AND `cartographer` fragment count > 0 → grants `archive_of_descent_recognition` and marks `vestigium:recognition_achieved` BYTE

Recognition is awarded once per player.

### NPC Types

Four NPC types spawn inside civilization sites. All are tagged via `vestigium:drowned_civ_npc` STRING PDC.

| Type | Entity | Appearance | Interaction |
|---|---|---|---|
| `refugee` | Drowned | Named `§8Refugee` | 4-step progressive dialogue (per-site counter) |
| `crafter` | Villager (Toolsmith) | Named `§3Drowned Crafter` | Native merchant GUI (4 offers: kelp→dried kelp, prismarine+emerald→nautilus shell, prismarine crystals→sea lantern, rare: 8 shells+16 emeralds→conduit) |
| `archivist` | Villager (Librarian) | Named `§bArchivist` | Delivers lore text from `drowned_civilization/{siteId}_archive` |
| `warden` | Drowned | Named `§4Door Warden` | Reports T4 unlock status |

### The Current Engine (Tier 3 Special)

A Tier 3 site with id `engine` applies passive buffs:
- Water Breathing I (persistent, refreshed each 20 ticks)
- Speed I (persistent, refreshed each 20 ticks)
- 5% chance per tick to show Engine ambient message

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vcivil site add <tier> <id> [name]` | `vestigium.ocean.admin` | Register site at your location |
| `/vcivil site remove <id>` | `vestigium.ocean.admin` | Remove site |
| `/vcivil site list` | `vestigium.ocean.admin` | List all sites |
| `/vcivil npc spawn <type> <siteId>` | `vestigium.ocean.admin` | Spawn NPC at your location |
| `/vcivil npc remove` | `vestigium.ocean.admin` | Remove nearest civ NPC within 5 blocks |
| `/vcivil unlock t4 <player>` | `vestigium.ocean.admin` | Grant Tier 4 access to a player |
| `/vcivil progress [player]` | `vestigium.ocean.admin` | Show player's site, T4, and recognition status |

Persistence: `plugins/VestigiumOcean/drowned_civ.yml`.

### PDC Keys (Player)

| Key | Type | Content |
|---|---|---|
| `vestigium:civ_visited` | STRING | Comma-delimited site ids with T4-blocked messages shown |
| `vestigium:civ_t4_unlocked` | BYTE | Set to 1 when T4 access granted |
| `vestigium:recognition_achieved` | BYTE | Set after Archive Recognition |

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
