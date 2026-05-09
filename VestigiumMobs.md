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

`NamedWardenManager` handles boss-tier Warden entities spawned by `StructureNPCSpawner` when a player enters a structure. It listens for `WorldBossSpawnEvent` via the EventBus.

Named Wardens:
- Have custom names (structure-specific)
- Have amplified stats compared to vanilla Wardens
- Reward `+100 omen` on kill
- Increment the killer's `vp_boss_kills` stat

Killing a Named Warden is required for some Cartographer Chain steps and the `warden_slayer`/`warden_bane` titles.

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
