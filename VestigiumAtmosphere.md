# VestigiumAtmosphere

Ambient audio, particle effects, and weather overlays that respond to omen level, season, time of day, and biome.

---

## Ambient Sound System

Ambient sounds play to individual players based on their surroundings and the current server state. All sounds are played client-side via `Player.playSound()` — no world sounds that other players would hear.

### Triggers

| Condition | Sound |
|---|---|
| Night + omen ≥ 400 | Low rumble, distant warden heartbeat |
| Cave biome | Dripping water, distant echo |
| Ocean biome + tidal phase HIGH | Wave crash, wind |
| Winter season | Wind howl, creaking ice |
| Cataclysm active | Event-specific ambient loop |

### TPS Gating

All atmospheric particles go through `ParticleManager` with `ParticlePriority.ATMOSPHERIC`, meaning they are the first priority level skipped when TPS drops below 18. Ambient audio is not TPS-gated (it costs nothing server-side).

---

## Particle Effects

Atmospheric particles are placed on the world around online players to reinforce the current state:

| State | Particle |
|---|---|
| Omen ≥ 600 | SCULK_CHARGE drifting upward at night |
| Cataclysm active | Effect-specific particles near epicenter |
| Winter | Occasional snowflake particles in exposed areas |
| Near structure | Subtle END_ROD glow |

---

## Sky Events

`SkyEventManager` manages sky-level events for NORMAL-environment worlds. Events are stored with expiry ticks in `activeEvents` map — no task state per player.

**Check cycle:** once per minute (1200 ticks) for meteor/aurora evaluation.  
**Tick cycle:** every 20 ticks for emitting particles during active events.

### Event Types

#### Meteor Shower
**Condition:** effective omen ≥ 500, night (time 13000–23000), 10% chance per check.  
**Duration:** 30 seconds.  
**Effects:** FLAME particle streaks emitted from 30 blocks above random players; server message "§6Streaks of fire cross the sky. The omen grows."; +10 omen on trigger.

#### Aurora
**Condition:** Winter season, night, effective omen < 300, 20% chance per check.  
**Duration:** 3 minutes.  
**Effects:** DRAGON_BREATH particles at Y+20–25 within ±15 horizontal blocks of each player (ATMOSPHERIC priority); message "§bThe sky moves in curtains of light. The cold has a memory."

#### Eclipse
**Trigger:** `OmenThresholdEvent` when omen crosses **700 ascending** (event-driven, no polling).  
**Duration:** 30 seconds.  
**Effects:** Message "§4The sun dims. Something passes between you and warmth."; +25 omen on trigger.

#### Starfall Vigil
**Trigger:** `CataclysmEndEvent` where cataclysm type is `STARFALL_VIGIL` or `THE_LONG_EXHALE`.  
**Duration:** 10 minutes (12000 ticks).  
**Effects:** END_ROD particles falling from Y+25–30 around each player (ATMOSPHERIC priority); message "§eThe vigil begins. The stars fall slowly, and the world breathes."; −30 omen on trigger.

---

## Weather Events

`WeatherEventManager` evaluates conditions every 5 seconds (100 ticks) per NORMAL-environment world. Events activate and deactivate on condition change (start/end messages sent once); effects tick every evaluation cycle.

### Event Types

| Event | Activation Condition | On Start | Tick Effect |
|---|---|---|---|
| `ACID_RAIN` | Cataclysm active + raining | "§2The rain hisses against stone. Something in it burns." | 0.5 damage to exposed (sky-lit) players |
| `SCULK_STORM` | Effective omen ≥ 600 + thundering | "§8The thunder has a heartbeat." | Blindness I (3s) to exposed players |
| `BLOOD_MOON` | Effective omen ≥ 400 + night + in-game day % 8 == 0 | "§4The moon has forgotten its color." | 5% chance per tick to add +1 omen |
| `DEAD_CALM` | Effective omen < 50 + no rain | "§aThe world exhales. For a moment, everything is still." | Regeneration I (6s) to all world players |
| `FROST_VEIL` | Winter season + raining | "§bA cold fog rolls in. The air tastes like iron." | Slowness I (6s) to exposed players |

"Exposed" means at or above the highest block at the player's X/Z — checked via `World.getHighestBlockYAt()`.

ACID_RAIN and SCULK_STORM send end messages when deactivated. BLOOD_MOON and DEAD_CALM do not.

---

## Overworld Night Events

`NightEventManager` (package `night`) activates in NORMAL-environment worlds between game-time 13 000 and 23 000. All effects are per-player (client-side only). Does not duplicate `SkyEventManager`'s AURORA (winter/low-omen) or STARFALL (cataclysm-end).

### Systems

#### The Watching Dark
**Condition:** omen ≥ 300, player outdoors. **Interval:** every 5–12 s per player.

Two `SOUL_FIRE_FLAME` particles spawn as a pair ~0.4 blocks apart (simulating eyes) at the player's eye level, 12–20 blocks away in a random direction. A quiet `ENTITY_PHANTOM_AMBIENT` sound plays on 1-in-3 firings.

#### Night Fog Banks
**Condition:** player in a fog biome (plains, meadow, swamp, mangrove_swamp, river, beach, stony_shore). **Interval:** every 2 s.

8 `CLOUD` particles placed within 5 blocks horizontally at ground level (+0 to +1.5 Y), creating rolling low fog.

#### Witch Lights
**Condition:** player in a forest/swamp biome (forest, flower_forest, birch, dark_forest, swamp, mangrove_swamp, windswept_forest). **Interval:** every 2 s.

3–5 `SOUL_FIRE_FLAME` particles placed at head-height + 1.5–3.5 Y within 8 horizontal blocks, simulating floating wisps. Occasional quiet `AMBIENT_CAVE` sound (1-in-8 chance).

#### The Pilgrim's Road
**Condition:** omen < 300, outdoors, no storm. **Resets** at dawn (time < 13 000).

A random angle is assigned at dusk and held for the night. Every 2 s, `SOUL` particles are placed at ground level every 2 blocks for 20 blocks ahead in that direction — a ghostly trail appearing to lead somewhere.

#### Memory Bleed
**Condition:** omen ≥ 200, outdoors. **Interval:** every 90–150 s per player (randomised).

Sends one of seven unsettling messages to the player and plays `AMBIENT_SOUL_SAND_VALLEY_MOOD` at 0.25 volume. Messages:
- "Something was standing here before you."
- "You catch the sound of breathing — not yours."
- "The dark moves differently when it believes you are not watching."
- "A familiar face at the edge of sight. Then nothing."
- "This ground has been walked before. Many times."
- "The night is not empty. It has never been empty."
- "You remember something you have never seen."

#### Foxfire Fields
**Condition:** warm/forest biome (plains, meadow, cherry_grove, forest, flower_forest, birch, savanna), outdoors. **Interval:** every 2 s.

4–8 `END_ROD` particles scattered within 8 blocks at ground level (+0 to +0.5 Y), simulating bioluminescent foxfire sparks.

#### Auroral Cascade
**Condition:** outdoors, omen ≥ 200. **Interval:** every 2 s.

Omen-responsive particles spawned 30–50 blocks above the player:

| Omen Range | Particle | Count |
|---|---|---|
| 200–399 | `DRAGON_BREATH` (blue-purple) | 4 |
| 400–599 | `CRIT` (golden sparks) | 5 |
| 600+ | `FLAME` (red-orange) | 6 |

#### The Midnight Toll
**Condition:** world time 18 000 ± 200 ticks (in-game midnight). **Fires once per in-game night** per world.

Plays `BLOCK_BELL_USE` at 0.5 volume to all outdoor players and sends the message: *"Somewhere in the dark, a bell marks the hour. No tower visible. No wind to carry it."*

---

## Ancient City Atmospheric Events

`AncientCityEventManager` (package `city`) manages eight layered atmospheric systems that activate whenever a player is in the `DEEP_DARK` biome at Y ≤ −20.

### Detection

A player is considered "in" an ancient city when `biome == DEEP_DARK && Y ≤ −20`. City identity uses a 512×512 block grid cell (floor-divided), stored as `"CX~CZ"` tokens in player PDC.

### Systems

#### Sculk Memory Pulses
Every 2 seconds: 6 `SCULK_SOUL` particles scattered within 4 blocks of the player. Occasionally accompanied by a quiet `BLOCK_SCULK_SENSOR_CLICKING` at low volume. Always active while in city.

#### The Recording
When a player dies in an ancient city, the death location is stored in PDC key `vestigium:city_death_locs` (STRING, up to 3 entries, format `X~Y~Z;...`). Every 10 seconds, `SOUL` particles form a ghost silhouette at any stored death location within 64 blocks of the player.

#### Resonant Frequency
Every 90–150 seconds (randomised): a low-pitched `ENTITY_WARDEN_HEARTBEAT` plays at 0.3 volume. Creates a subtle felt "pulse" from the depths.

#### Sculk Bloom Events
Every 60–180 seconds: 30 `SCULK_SOUL` particles burst outward from the player + `BLOCK_SCULK_CATALYST_BLOOM` sound at 0.8 volume.

#### The Choir
Every 30–90 seconds: a three-part staggered sound sequence — `ENTITY_WARDEN_AMBIENT` (t+0), `AMBIENT_SOUL_SAND_VALLEY_MOOD` (t+2 s), `ENTITY_WARDEN_LISTENING_ANGRY` (t+4 s). Each at low volume.

#### Echo of the Last Night
Fires **once per player per city cell** on first entry. Stores the visited cell in `vestigium:city_visits` STRING PDC. Schedules five lore messages 3 seconds apart:
1. "A silence older than stone descends around you."
2. "You feel the weight of thousands of years of dark."
3. "This city does not sleep. It simply waits."
4. "Shapes at the edge of perception resolve and vanish."
5. "You have the distinct sense of being counted."

Each message is accompanied by a quiet `AMBIENT_SOUL_SAND_VALLEY_MOOD` sound.

#### The Warden's Shadow
Requires **The Aware tier ≥ 2**. Every 3–7 minutes: plays `ENTITY_WARDEN_NEARBY_CLOSEST` (0.6 volume), spawns 10 `SOUL` particles in a directional stream across 5 blocks, and sends actionbar "§8Something moves in the dark."

#### The Aware
Tracks continuous time in the city per player. Five escalating tiers:

| Tier | Elapsed | Message | Effect |
|---|---|---|---|
| 1 | 4 min | "The dark is very still here." | 8 SCULK_SOUL particles |
| 2 | 8 min | "Something registers your presence." | WARDEN_LISTENING_ANGRY + 12 SCULK_SOUL |
| 3 | 12 min | "The city has noticed you." | WARDEN_NEARBY_CLOSE + 16 SOUL particles |
| 4 | 16 min | "Do not linger here." | WARDEN_HEARTBEAT + 20 SOUL particles |
| 5 | 20 min | "§4You have been here too long." | WARDEN_AMBIENT + permanent Darkness potion effect |

Tier resets when the player leaves the city (biome or Y check fails).

### PDC Keys (Player)

| Key | Type | Content |
|---|---|---|
| `vestigium:city_visits` | STRING | `CX~CZ;CX~CZ;...` grid cells visited |
| `vestigium:city_death_locs` | STRING | `X~Y~Z;...` death locations (max 3) |
