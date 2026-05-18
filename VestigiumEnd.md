# VestigiumEnd

End dimension mechanics: 7 biome zones with distinct Enderman behaviour, 8 End structure types, void corruption, dragon echo, End lore systems, and End-specific mob variants.

---

## End Biome Zones

`EndBiomeManager` classifies every End player into one of 7 zones based on their vanilla biome and coordinates. Zone is read inline each tick — never cached. The lore fragment for each zone acts as the first-visit guard (O(1) PDC read).

### Zone Classification

| Zone | Vanilla Biome | Additional Condition |
|---|---|---|
| The Crucible | `THE_END` | — or within 200 blocks of world origin (X/Z) |
| Resonance Fields | `END_HIGHLANDS` | — |
| Verdant Remnant | `END_MIDLANDS` | — |
| Ashen Wastes | `END_BARRENS` | Y ≥ 55 |
| Mourning Shallows | `END_BARRENS` | Y < 55 |
| Drifting Islands | `SMALL_END_ISLANDS` | chunk parity (abs(cx) + abs(cz)) & 1 == 0 |
| Petrified Archive | `SMALL_END_ISLANDS` | chunk parity odd |

### Zone Properties

| Zone | Enderman Behaviour | Passive Effects |
|---|---|---|
| The Crucible | Default | `DRAGON_BREATH` particles; 60–120 s ambient lore |
| Resonance Fields | Suppressed (teleport away on target event) | `END_ROD` particles; `AMETHYST_BLOCK_CHIME` ambient; 40–80 s lore |
| Verdant Remnant | Suppressed (target cancelled) | `COMPOSTER` particles; 60–120 s lore |
| Ashen Wastes | Provoked (10% chance to set target idle Enderman) | `ASH` particles; 45–90 s lore |
| Mourning Shallows | Avoidant | `FALLING_WATER` particles; 50–100 s lore |
| Drifting Islands | Default | `END_ROD` particles; Slowness I (persistent passive) |
| Petrified Archive | Provoked (12.5% chance to aggro all idle Endermen within 15 blocks) | No particles; 30–70 s lore |

Enderman suppression in Verdant Remnant and Resonance Fields is event-driven via `EntityTargetLivingEntityEvent` at LOW priority — no spatial scan cost.

### First-Visit Fragments

Each zone grants one lore fragment on first entry:

| Zone | Fragment ID |
|---|---|
| Ashen Wastes | `ashen_wastes_visitor` |
| Verdant Remnant | `verdant_remnant_observer` |
| Resonance Fields | `resonance_fields_witness` |
| The Crucible | `the_crucible_presence` |
| Petrified Archive | `petrified_archive_exposure` |
| Mourning Shallows | `mourning_shallows_descent` |
| Drifting Islands | `drifting_islands_passage` |

---

## End Structures

`EndStructureManager` manages 8 End structure types. Sites are admin-registered via `/vestructure add <type> <id> [name]` at the player's current location. Persistence: `plugins/VestigiumEnd/end_structures.yml`.

### Structure Types

| Type | Trigger Radius | Behaviour |
|---|---|---|
| `WITNESS_TOWER` | 24 | First visit: grants `witness_tower_{id}` lore fragment + plays CONDUIT_AMBIENT; passive: clears Enderman targets within 12 blocks + END_ROD particles overhead |
| `THE_CRADLE` | 24 | Once per player: grants `cradle_origin_witnessed`; delivers 5-message sequence (3-second gaps) with DRAGON_BREATH spiral particles |
| `SUNDERED_SANCTUM` | 32 | 3-part completion across 3 separate sites; server broadcast + `sundered_sanctum_complete` fragment when all 3 visited |
| `CARTOGRAPHERS_OBSERVATORY` | 32 | First visit: grants `cartographers_observatory_reached` fragment; passive: rotating END_ROD ring 15 blocks above center |
| `VOID_ANCHOR` | 12 | First visit: binds player PDC to this site id (`vestigium:void_anchor_bound`); grants `void_anchor_{id}` fragment |
| `HOLLOW_THRONE` | 20 | Approach unarmed + stand still 30 s → audience granted; grants `hollow_throne_audience` fragment + 4-message lore sequence |
| `FRAGMENT_DUNGEON` | 20 | Shows compass arrow in actionbar while within 64 blocks (before discovery); first visit: grants `fragment_dungeon_{id}` fragment |
| `MIRROR_POOL` | 24 | Atmospheric only: rotating DRIPPING_WATER ring + END_ROD underside; 60–120 s ambient messages |

### The Regent (Hollow Throne NPC)

An Enderman entity (`setAI(false)`, invulnerable, persistent) named `§5The Regent`. Spawned via `/vestructure npc spawn <siteId>`. On direct right-click interaction it replies: "§8The Regent does not respond to direct interaction. Approach unarmed. Stand still. Wait."

Audience progress is tracked in real-time: the player must be unarmed (no sword/axe/bow/crossbow/trident in main hand) and stationary (no X/Y/Z change on `PlayerMoveEvent` for 30 seconds within the site radius). An actionbar hint appears every 10 seconds after the first 5 seconds of valid approach.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vestructure add <type> <id> [name]` | `vestigium.end.admin` | Register site at your location |
| `/vestructure remove <id>` | `vestigium.end.admin` | Remove site |
| `/vestructure list` | `vestigium.end.admin` | List all End sites |
| `/vestructure npc spawn <siteId>` | `vestigium.end.admin` | Spawn The Regent at your location |
| `/vestructure npc remove` | `vestigium.end.admin` | Remove nearest structure NPC within 5 blocks |
| `/vestructure sanctumpart <id> <1\|2\|3>` | `vestigium.end.admin` | Assign a sanctum part number to a site |

### PDC Keys (Player)

| Key | Type | Content |
|---|---|---|
| `vestigium:end_sites_visited` | STRING | Comma-delimited site ids visited |
| `vestigium:cradle_witnessed` | BYTE | Set on Cradle visit |
| `vestigium:sanctum_parts` | STRING | Comma-delimited parts seen ("1", "2", "3") |
| `vestigium:void_anchor_bound` | STRING | Site id of bound Void Anchor |
| `vestigium:hollow_throne_audience` | BYTE | Set when audience is granted |

---

## Void Corruption

`VoidCorruptionManager` tracks corruption spread across End islands. Corruption originates from the main End island and spreads outward when omen is high.

### Spread Rules

- Corruption checks run on an async task (stored field, cancelled on shutdown)
- Each tick samples loaded End chunks; 5% spread chance per adjacent chunk when omen ≥ 600
- Corrupted chunks have End Stone replaced with a corrupted variant at a random surface block
- Protected regions (ProtectionAPI) are never corrupted
- Corruption recedes naturally at –1 chunk per day when omen drops below 400

### Effects on Corrupted Chunks

- All mobs in corrupted chunks gain Wither I permanently
- Players in corrupted chunks receive Wither I (1s, refreshed each 10 ticks)
- Particle effects: SCULK_CHARGE and DRAGON_BREATH around corrupted blocks

---

## Dragon Echo

`DragonEchoManager` manages the Dragon Echo event — a periodic re-echo of the Ender Dragon's presence after it has been defeated.

### Trigger

Dragon Echo activates:
- 30 minutes after the Ender Dragon is killed (one-shot `runTaskLater`)
- Repeats if omen remains ≥ 500 at next check

### Effects

- Dragon scream particles spiral outward from the End portal
- All End mobs within 100 blocks gain +15% speed for 2 minutes
- Players hear the dragon roar sound without a dragon entity being present
- Fires a particle beam toward the player who landed the killing blow (if still online)

---

## End Atmospheric Events

`EndAtmosphereManager` (package `atmosphere`) runs a 40-tick task for all players in `THE_END` environment.

### Systems

#### Shattering Echoes
Every 60–120 s: plays `ENTITY_ENDER_DRAGON_HURT` at 0.3 volume at a random offset up to 15 blocks away, spawns 12 `CRIT` particles at the same location. Sends "§8Something shatters in the distance." on 1-in-3 firings.

#### Void Whispers
Every 90–150 s: plays `ENTITY_ENDERMAN_STARE` at 0.1 volume + sends one of six lines:
- "You should not be here."
- "The void has a sound. You are hearing it now."
- "Everything that enters the End becomes part of the End."
- "The silence between heartbeats is not empty."
- "The island is watching. It has always been watching."
- "You are very small, and the void is very patient."

#### Enderman Convergence
Checked every 40 ticks. When 5+ Endermen are within 20 blocks of the player and the 30 s per-player cooldown has expired: plays `ENTITY_ENDERMAN_AMBIENT` at 0.6 volume, spawns 30 `DRAGON_BREATH` particles, sends "§5The Endermen regard you with singular attention."

#### Dragon's Breath as Lament
Active only when the world's dragon battle reports `hasBeenPreviouslyKilled() == true`. Every 80 ticks: 5 `DRAGON_BREATH` particles at Y+20–30 above the player drift slowly downward.

#### Void Tide
World-level event, every 3–5 minutes. Fires to all players in the world: plays `ENTITY_ENDERMAN_AMBIENT` at world spawn, spawns 25 `DRAGON_BREATH` particles around each player, sends "§5A tide passes through the End. Something shifted.", adds +1 omen.

#### Star Map Ceiling
Every 60–90 s: 8 `END_ROD` particles scattered at Y+40–80 within 20 horizontal blocks of the player, simulating stars in the void above.

---

## End Mob Variants

Four End-dimension variants and one overworld variant. All tagged via PDC `vestigium:end_mob_variant`.

| Variant ID | Base Mob | Chance | World | Behaviour |
|---|---|---|---|---|
| `shulker_sentinel` | Shulker | 2% | The End | +100% HP; guaranteed shulker shell drop |
| `void_touched_enderman` | Enderman | ~1% | The End | Glowing; on death spawns 2 Vex, drops 3 ender pearls, +5 omen |
| `chorus_phantom_end` | Enderman | ~0.3% | The End | Applies Levitation I on hit; drops 2 chorus fruit |
| `corrupted_endermite` | Endermite | 5% | The End | Glowing; applies Blindness (2s) on hit; drops nether quartz |
| `wailing_phantom` | Phantom | 3% | Any world | On death: phantom scream sound + Slowness II + Weakness I to all players within 10 blocks for 5 seconds |

`chorus_phantom_end` and `void_touched_enderman` both roll on Enderman spawns — chorus phantom takes priority at the lower roll threshold (1 in 300 vs 1 in 100).

`wailing_phantom` is handled in a separate spawn listener without the End environment restriction, since phantoms spawn in the overworld.

---

## End Lore Systems

`EndLoreManager` (`com.vestigium.vestigiumend.lore`) implements four interlocking lore mechanics.

### Bound Dragon Dialogue

While an active Ender Dragon is within **40 blocks** of a player, a random atmospheric actionbar message is displayed from a pool of 10 (10-second cooldown per player). Messages hint at the dragon's residual consciousness and cyclical memory. Checked every 5 ticks.

### Dragon Seal Fragments

One lore fragment per dragon kill. All End players within **150 blocks** of the kill receive a seal. Up to 5 total per player (`vestigium:dragon_seal_count` INTEGER PDC). At 5 seals a completion message fires.

Fragment IDs: `dragon_seal_01` through `dragon_seal_05`. Bundled lore: `dragon_seal.yml`.

Three quest hooks in VestigiumQuests:

| Quest ID | Faction | Type | Requirement |
|---|---|---|---|
| `end_seal_collection` | end_remnants | LORE × 5 | Collect all 5 dragon seal fragments |
| `end_witness_chain` | end_remnants | LORE × 6 | Complete the Witness chain |
| `conclave_convergence` | conclave | LORE × 1 | Witness the Convergence Point |

### The Convergence Point

Standing within **15 blocks of the End world spawn** for **10 seconds** (no X/Z movement) triggers a once-per-player 5-message lore sequence (3-second gaps). Awards `convergence_point_main` fragment. Gate: `vestigium:convergence_witnessed` BYTE.

The final Convergence message also fires the last step of the Witness chain.

### Enderman Witness Chain

Six sequential steps tracked via `vestigium:witness_step` INTEGER PDC. Each step grants `enderman_witness_01` through `enderman_witness_06`. Completion sets `vestigium:witness_complete` BYTE.

| Step | Trigger |
|---|---|
| 1 | Enter the End for the first time |
| 2 | Kill 1 Enderman in the End |
| 3 | Kill 10 Endermen in the End (`vestigium:enderman_end_kills`) |
| 4 | Stand still 30s in the End while a nearby Enderman isn't targeting you |
| 5 | 5+ Endermen within 10 blocks simultaneously |
| 6 | Witness The Convergence Point |

Bundled lore files: `enderman_witness.yml`, `end_convergence.yml`.
