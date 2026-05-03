# VestigiumMobs

Custom mob definitions, rare hostile variants, territorial and seasonal passive wildlife, the player minion system, and named Wardens.

---

## Custom Hostile Variants

Rare variants of vanilla mobs that spawn naturally (NATURAL or CHUNK_GEN reason). Each has a low spawn chance and unique stats or drops.

| Mob | Chance | Changes |
|---|---|---|
| **Ancient Zombie** | 2% | +50% max HP, always glowing, drops ancient_debris on death, adds +5 omen |
| **Sculk-Infested Skeleton** | 1% | Applies Wither II (4s) on each arrow hit |
| **Tide-Touched Drowned** | 3% | Drops nautilus shell on death |
| **Void Walker Enderman** | 0.5% | +30% movement speed, teleports the last player who struck it on each hit |

Biome-specific variants (caves, nether, ocean, end) are managed by their respective dimension modules — see [VestigiumCaves](VestigiumCaves), [VestigiumNether](VestigiumNether), [VestigiumOcean](VestigiumOcean), [VestigiumEnd](VestigiumEnd).

Variants are tagged via PDC (`vestigium:hostile_variant`) so other systems can identify them.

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

## Minion System

Players can summon personal minions (up to a cap) that fight alongside them. Minions are tied to their owner via PDC and are removed when the owner dies or disconnects.

### Minion Tiers

| Tier | HP Multiplier | Damage Multiplier | Entity Type |
|---|---|---|---|
| T1 | 1.0× | 1.0× | Zombie |
| T2 | 1.5× | 1.25× | Zombie |
| T3 | 2.0× | 1.5× | **Skeleton** |

Minion data is in-memory (owner UUID → list of minion UUIDs). `saveAll()` is called on server shutdown.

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

## Commands

| Command | Permission | Description |
|---|---|---|
| `/minion summon` | `vestigium.minion` | Summon a minion at current tier |
| `/minion dismiss` | `vestigium.minion` | Dismiss all active minions |
| `/minion tier` | `vestigium.minion` | Show current minion tier |
