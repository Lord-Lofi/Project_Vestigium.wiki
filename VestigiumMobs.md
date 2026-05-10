# VestigiumMobs

Custom mob definitions, rare hostile variants, territorial and seasonal passive wildlife, the player minion system, and named Wardens.

---

## Custom Hostile Variants

Rare variants of vanilla mobs that spawn naturally (NATURAL or CHUNK_GEN reason). Each has a low spawn chance and unique stats or drops.

| Mob | Chance | Changes |
|---|---|---|
### Overworld — Generic Biome Variants (`CustomHostileMobManager`)

Spawn on any natural overworld spawn, no biome restriction.

| Mob | Chance | Changes |
|---|---|---|
| **Ancient Zombie** | 2% of Zombies | +50% max HP, always glowing, drops ancient_debris, adds +5 omen |
| **Sculk-Infested Skeleton** | 1% of Skeletons | Applies Wither II (4 s) on each hit |
| **Tide-Touched Drowned** | 3% of Drowned | Drops nautilus_shell on death |
| **Void Walker Enderman** | 0.5% of Endermen | +30% movement speed, teleports last attacker on each hit |

PDC key: `vestigium:mob_variant`

---

### Overworld — Surface Hostile Specialists

#### Hollow Knight (`HollowKnightManager`)

- **Spawn**: 1% of Skeletons at Y ≥ 40 in the overworld.
- **Stats**: +50% max HP; spawns wearing full iron armour (no armour drop).
- **Parry**: 30% chance to reduce incoming player damage by 75% and knock the attacker back. Sends `§7The knight parries your blow!` to the attacker.
- **Drop**: `iron_sword` on death.
- PDC key: `vestigium:hollow_knight_variant`

#### Thornback (`ThornbackManager`)

- **Spawn**: 2% of Zombies at Y ≥ 40 in the overworld.
- **Retaliation**: When struck by a player, immediately fires 2 arrows with slight random spread toward the attacker.
- **Drop**: **Spine Fragment** (prismarine_shard, custom name/lore) on death.
- PDC key: `vestigium:thornback_variant`

---

### Overworld — Biome-Specific Hostile Specialists

#### Fen Witch (`FenWitchManager`)

- **Spawn**: 2% of Witches in swamp biomes.
- **Phase 1** (> 50% HP): every hit applies Wither I (3 s) + Slowness II (4 s) to the target.
- **Phase 2** (≤ 50% HP, triggered once): gains 40% movement speed boost, custom name changes to `§cFen Witch §4[Enraged]`, summons 1–2 **Bound Vex**.
- PDC keys: `vestigium:fen_witch_variant`, `vestigium:fen_witch_phase` (1 or 2)

#### Tide Lurker (`TideLurkerManager`)

- **Spawn**: 2% of Drowned in deep_ocean biomes **during a storm while `SeasonAPI.isHighTide()` is true**.
- **Stats**: +75% max HP.
- **Boat damage**: a repeating task (every 20 ticks) damages any boat within 2 blocks for 3 HP.
- **Despawn**: the same task removes the Lurker when neither high tide nor storm is active.
- PDC key: `vestigium:tide_lurker_variant`

---

### Deep Overworld — Echo Beast (`EchoBeastManager`)

- **Spawn**: 0.5% of Zombies at Y ≤ −20 in the overworld.
- **Stats**: +50% max HP.
- **Sound detection**: Registers player actions as audio proxies:
  - `BlockBreakEvent` — block broken by a player
  - `PlayerInteractEvent` — player interacting with a block (e.g. opening a chest)
  - `EntityDamageEvent` (FALL cause) — player fall damage
- Any Echo Beast within 32 blocks of the sound event gets its target location updated.
- A repeating task (every 40 ticks) calls `Pathfinder.moveTo(target, 1.2)` for each active Echo Beast. The target is cleared once the mob is within 2 blocks.
- PDC key: `vestigium:echo_beast_variant`

---

### Dimension-Specific Variants

Biome-specific variants for caves, nether, ocean, and end are managed by their own dimension modules:

- [VestigiumCaves](VestigiumCaves) — Drowned Archivist, Crystal Lurker, Fungal Crawler
- [VestigiumNether](VestigiumNether) — Ancient Ghast, Corrupted Piglin, Wither Remnant, Soul-Touched Skeleton, Warped Stalker, Pack Hoglin, Magma Brute
- [VestigiumOcean](VestigiumOcean) — Tide-Touched Drowned (deep), Phantom Squid, Dolphin Pod Leader, Coral Guardian, Storm Surge Drowned
- [VestigiumEnd](VestigiumEnd) — Void-Touched Enderman, Chorus Phantom, Corrupted Endermite, Wailing Phantom (all worlds)

---

## Passive Mob Manager

Manages territorial and seasonal behaviour for passive wildlife.

### Pack Wolves

15% of naturally-spawning wolves are **Pack Alphas**:
- Named `§cPack Alpha` (visible name tag)
- +25% max HP, healed to new max on spawn
- Tagged with PDC `vestigium:pack_role = "alpha"`

### Seasonal Foxes (Autumn)

During Autumn, foxes that spawn naturally receive +10% base HP to represent hardier seasonal foxes.

### Swift Horses (Spring)

During Spring, 10% of naturally-spawning horses become **Swift** variants:
- Named `§aSwift <Color>` (e.g. `§aSwift Brown`)
- +15% movement speed
- Tagged with PDC `vestigium:seasonal_buff = "swift"`

### Winter Slow

During Winter, all passive land Animals (excluding wolves and bees) spawn with **–30% movement speed**, tagged `vestigium:seasonal_buff = "winter_slow"`.

---

## Player Minion System

Players can summon personal minions using `/minion`. Up to **3 minions** can be active simultaneously, with a maximum of **1 per role**. All minions are dismissed when the owner dies or disconnects.

Permission: `vestigium.minion` (default: `true`)

### Roles

| Role | Entity | HP | Key behavior |
|---|---|---|---|
| **Shade** | Zombie | 1.5× | Permanently invisible; +50% damage and speed |
| **Sentinel Golem** | Iron Golem | 2.0× | Every 2 s: sets target of all nearby hostiles (8 block radius) to the Golem |
| **Guiding Wisp** | Allay | 0.5× | Follows player; emits §eGLOW§r particles around owner when within 10 blocks |
| **Hexblade** | Stray | 1.0× | Natural slowness tipped arrows; additionally applies Weakness I + Slowness I (10 s) on arrow hit |
| **Harvester** | Drowned | 1.0× | Every 2 s: teleports dropped items within 5 blocks directly into owner's inventory |
| **Scout** | Zombie | 1.0× | Every 2 s: sends actionbar count of hostile mobs within 20 blocks (`§c2 hostiles detected nearby`) |

PDC keys: `vestigium:player_minion_owner` (STRING, owner UUID), `vestigium:player_minion_role` (STRING, lowercase role name)

### Commands

| Command | Description |
|---|---|
| `/minion summon <role>` | Summon a minion of the given role |
| `/minion dismiss <role\|all>` | Dismiss a specific role or all active minions |
| `/minion list` | Show active minions and their status |

### Internal Minion System (NPC/Boss-owned)

`MinionSystem` handles boss and NPC-spawned minions (T1/T2/T3 Zombie/Skeleton tiers). This is separate from the player system — it is used by `NamedWardenManager` and other spawners. PDC keys: `vestigium:minion_owner`, `vestigium:minion_tier`.

---

## Named Wardens

`NamedWardenManager` — five boss-tier Wardens with unique abilities that fire on periodic intervals while the boss is alive. Spawned via `/vcwarden spawn <type>` (op-only) or through scripted structure events. On spawn: omen added and nearby players notified. On death: omen subtracted, killer's kill count PDC incremented, unique drop granted.

PDC key: `vestigium:named_warden_type` (String, warden type key)

### Warden Profiles

| Type | Name | HP Multiplier | Omen | Ability (interval) |
|---|---|---|---|---|
| `the_harbinger` | §4The Harbinger | 5× | +30 | **Sonic Boom** (8s) — knockback + 4 damage + Slowness II to all within 20 blocks |
| `echo_sovereign` | §5Echo Sovereign | 4× | +20 | **Echo Bind** (10s) — Glowing + Slowness I to all within 15 blocks for 5s |
| `deep_architect` | §9The Deep Architect | 3.5× | +15 | **Sculk Surge** (12s) — Slowness II + Mining Fatigue + place sculk near a random target |
| `pale_listener` | §fThe Pale Listener | 3× | +10 | **Sensory Silence** (8s) — Blindness + Darkness to all within 12 blocks for 4s |
| `final_chorus` | §dThe Final Chorus | 5.5× | +50 | **Resonance** (6s) — 6 damage + brief Levitation to all within 25 blocks |

### Drops

| Type | Drop |
|---|---|
| `the_harbinger` | `nether_star` |
| `echo_sovereign` | `echo_shard` ×3 |
| `deep_architect` | `sculk_catalyst` |
| `pale_listener` | `amethyst_shard` ×5 |
| `final_chorus` | `dragon_egg` |

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vcwarden spawn <type>` | `vestigium.warden.admin` | Spawn a named Warden at your location |

---

## World Bosses

World-boss-tier encounters with full phase management, server-wide broadcasts, and OmenAPI integration. Only one instance of each boss can exist at a time.

### The Leviathan (`LeviathanManager`)

An Elder Guardian with 500 HP that spawns naturally in deep-ocean biomes when the world is thundering and a player is below Y=30. Enforces a **30-minute server-wide cooldown** between spawns.

**Phase abilities (start immediately on spawn):**

| Ability | Interval | Effect |
|---|---|---|
| Tidal Surge | 5s | Knocks all players within 80 blocks away from the boss + bubble particles |
| Abyssal Ink | 15s | Blindness II + Slowness II to all within 20 blocks |

**Phase transitions:**

| Threshold | Event |
|---|---|
| ≤ 50% HP | Spawns 3 **Tide Servant** Drowned at cardinal offsets |
| ≤ 25% HP | Adds Vortex Pull (every 20s) — pulls all players toward boss + Weakness II |

- Spawn broadcast: `§3§l⚡ THE LEVIATHAN RISES §r§3in <world> [x, z]!`
- Death broadcast: `§3⚡ The Leviathan has been slain by <player>.`
- Omen: +40 on spawn, −20 on death
- Drop: **Leviathan's Eye** (Heart of the Sea, unique lore) + Nautilus Shell ×8 + Prismarine Shard ×16 + Prismarine Crystals ×8
- PDC key: `vestigium:leviathan` (BYTE) on the entity

### The Sunken God (`SunkenGodManager`)

A Warden with 800 HP awakened through a **player ritual**. A perpetual Water Breathing task keeps it viable underwater.

**Ritual:** While submerged below Y=0 during a thunderstorm, drop a **Heart of the Sea**. The item is consumed and a 30-second channeling countdown begins with escalating particles (SOUL_FIRE_FLAME → SOUL → SCULK_SOUL) and shriek sounds. The boss spawns at the ritual location when the countdown completes.

**Phase abilities:**

| Ability | Interval | Effect |
|---|---|---|
| Abyssal Shockwave | 10s | Weakness II + Slowness II to all within 80 blocks |
| Dark Tide | 20s | Blindness + Darkness to all within 80 blocks |

**Phase transitions:**

| Threshold | Event |
|---|---|
| ≤ 50% HP | Spawns 5 **Sunken Acolyte** Drowned in a ring |
| ≤ 25% HP | Immediate 8-damage burst + soul particle storm to all within 80 blocks |

- Spawn broadcast: `§4§l⚠ THE SUNKEN GOD HAS AWAKENED §r§4in <world> [x, y, z]!`
- Death broadcast: `§5The Sunken God has been vanquished by <player>.`
- Omen: +60 on spawn, −30 on death
- Drop: **Fragment of the Sunken God** (Amethyst Shard, unique lore) + Sponge ×8 + Prismarine ×16 + Echo Shard ×3
- PDC key: `vestigium:sunken_god` (BYTE) on the entity

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vcboss spawn leviathan` | `vestigium.boss.admin` | Force-spawn the Leviathan at your location |
| `/vcboss spawn sunken_god` | `vestigium.boss.admin` | Force-spawn the Sunken God at your location |

---

## Passive Unique Mobs

### The Worm (`TheWormManager`)

A purely atmospheric world event — no entity exists. Every **15 seconds** there is a 5% chance a worm event fires near a random overworld player. The worm carves a **12-block underground tunnel** through natural stone/deepslate/dirt, exposing existing ore veins adjacent to the carved path. CRIT particles erupt at the surface along the path and a muffled rumbling sound plays.

- Skips blocks protected by `ProtectionAPI`
- Only replaces: Stone, Deepslate, Dirt, Gravel, Andesite, Diorite, Granite, Tuff, Calcite, and their variants
- No entity, no drops, no kill credit

### Shadow Fauna (`ShadowFaunaManager`)

**8% chance** on natural nighttime spawns (game-time 13 000–23 000) for Cow, Pig, Sheep, Horse, Rabbit, or Llama to become a Shadow Fauna.

- Named `§8Shadow <Type>`, name tag hidden by default
- Tagged with PDC `vestigium:shadow_fauna` (BYTE)
- Every second: if a player within 16 blocks has **block light > 7** at their feet (torch, lantern, etc.), the fauna is velocity-pushed away from that player
- At sunrise: despawns with a SMOKE particle burst + quiet teleport sound
- No drops

### Mythic Beasts (`MythicBeastManager`)

One unique named animal per season. Eligible mobs vary by season:

| Season | Eligible Mobs |
|---|---|
| Spring | Wolf, Fox, Horse |
| Summer | Ocelot, Parrot, Panda |
| Autumn | Wolf, Polar Bear |
| Winter | Polar Bear, Goat |

**1-in-5000 chance** on natural spawns for an eligible mob to become the Mythic Beast. Only one can exist at a time — once one spawns, the slot is locked until it dies or the season changes.

The name is **seeded by season + year** so the same title recurs each server anniversary (e.g. "§6The §ePale Wanderer"). Stats: **3× base HP**, persistent, won't despawn.

- Spawn broadcast: `§6§lA MYTHIC BEAST HAS APPEARED: <name> §6in <world> [x, z]!`
- Death broadcast: `§6The Mythic Beast <name> §6has been slain by <player>.`
- Drop: **Mythic Trophy** (Nether Star, unique lore) — one exists per season
- UUID persisted to `plugins/VestigiumMobs/mythic_beast.yml`; slot resets on `SeasonChangeEvent` (EventBus)
- PDC key: `vestigium:mythic_beast` (STRING, beast name) on the entity

---

---

## Territorial Wildlife

`TerritorialWildlifeManager` (package `wildlife`) manages biome apex predators — rare, persistent variants of natural mobs that escalate through three response tiers when a player enters their territory.

### Apex Predators

Spawn at **2% chance** on natural/chunk-gen spawns in their home biomes. Tagged `vestigium:apex_predator` (STRING = ApexType name). Persistent, won't despawn.

| Type | Entity | Home Biomes | HP | Drop |
|---|---|---|---|---|
| `ARCTIC_SOVEREIGN` | Polar Bear | snowy_plains, snowy_taiga, frozen_ocean, ice_spikes, frozen/jagged peaks, grove | 40 | Arctic Pelt (packed ice) |
| `PACK_SOVEREIGN` | Wolf | taiga, old_growth_spruce_taiga, old_growth_pine_taiga | 30 | Wolf Fang (bone) |
| `JUNGLE_STALKER` | Ocelot | jungle, sparse_jungle, bamboo_jungle | 24 | Ocelot Claw (flint) |
| `SWAMP_BROODMOTHER` | Spider | swamp, mangrove_swamp, dark_forest | 35 | Brood Sac (fermented_spider_eye) |
| `MOUNTAIN_SOVEREIGN` | Goat | stony_peaks, windswept_hills, windswept_gravelly_hills, windswept_forest | 32 | Summit Crystal (quartz) |

### Tier Escalation

Tracked per-player (one active apex threat at a time). Checked every 20 ticks.

| Tier | Trigger | Effect |
|---|---|---|
| **1 — Warn** | Player within 24 blocks | Predator looks at player, warning sound + smoke particles, actionbar "watches you from its territory." Lasts 10 s. |
| **2 — Patrol** | 10 s in tier 1 | Slow pursuit via `Pathfinder.moveTo(player, 0.6)`, actionbar "begins to circle you." Lasts 10 s. |
| **3 — Pursue** | 10 s in tier 2, or player within 8 blocks at any time | `setTarget(player)`, pursue sound, actionbar "is pursuing you!" |

Leaving outer radius (24 blocks) resets the threat state and clears the predator's target.

### On Kill

- Unique named drop replaces any vanilla drops of the same material
- Territory marker appended to `vestigium:apex_territories` STRING PDC (`TYPE~X~Z;...`)
- First kill ever sets `vestigium:apex_first_kill` BYTE and sends achievement message

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/minion summon` | `vestigium.minion` | Summon a minion at current tier |
| `/minion dismiss` | `vestigium.minion` | Dismiss all active minions |
| `/minion tier` | `vestigium.minion` | Show current minion tier |
