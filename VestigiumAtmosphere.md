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

## Weather Overlay

VestigiumAtmosphere can trigger custom weather sequences (beyond vanilla rain/thunder) that align with cataclysm events:

- **Blood Rain** — red-tinted particle rain during Blood Moon cataclysm
- **Ash Fall** — grey particle fallout after Volcanic Eruption
- **Void Static** — flickering particle static during Planar Rift

These are visual only and do not affect block physics.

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
