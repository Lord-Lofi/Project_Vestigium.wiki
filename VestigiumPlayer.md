# VestigiumPlayer

Tracks per-player statistics, manages player data persistence, and awards titles based on milestones.

---

## Player Data

Player data is dual-persisted:
1. **PDC (online)** — all keys written to the Player entity's PersistentDataContainer for instant access while the player is online.
2. **YAML backup** — written to `plugins/VestigiumPlayer/players/{uuid}.yml` on quit and server shutdown. Loaded back into PDC on join for any keys not already present.

This means player data survives entity removal or world reloads without needing a database.

### Tracked Keys

| Key | Type | Description |
|---|---|---|
| `vp_playtime` | Long | Total playtime in ticks |
| `vp_active_title` | String | Currently displayed title ID |
| `vp_unlocked_titles` | String (comma-delimited) | All earned title IDs |
| `vp_cataclysms` | Integer | Cataclysms survived |
| `vp_structures` | Integer | Structures discovered |
| `vp_boss_kills` | Integer | Named Wardens killed |
| `vp_lore_frags` | Integer | Lore fragments collected |
| `notoriety` | Integer (0–200) | Notoriety score (see Notoriety System below) |

---

## Stat Tracking

`PlayerStatTracker` listens to both Bukkit events and EventBus events:

| Source | Event | Effect |
|---|---|---|
| EventBus | `CataclysmStartEvent` | Records survivor list |
| EventBus | `CataclysmEndEvent` | Increments `vp_cataclysms` for survivors |
| EventBus | `LoreFragmentGrantedEvent` | Increments `vp_lore_frags` |
| Bukkit | `PlayerMoveEvent` | Detects structure entry via BlockStructureTag; increments `vp_structures` |
| Bukkit | `EntityDeathEvent` | Named Warden kills increment `vp_boss_kills` |

---

## Titles

Ten titles are available, each gated on a stat milestone:

| Title ID | Display | Requirement |
|---|---|---|
| `wanderer` | Wanderer | Starting title (all players) |
| `cartographer` | Cartographer | 10 structures discovered |
| `survivor` | Survivor | 1 cataclysm survived |
| `veteran` | Veteran | 5 cataclysms survived |
| `warden_slayer` | Warden Slayer | 1 Named Warden killed |
| `warden_bane` | Warden Bane | 5 Named Wardens killed |
| `lore_seeker` | Lore Seeker | 25 lore fragments collected |
| `archivist` | Archivist | 100 lore fragments collected |
| `deep_walker` | Deep Walker | 25 structures discovered |
| `the_terminus` | The Terminus | Completed Final Cartographer Chain |

`the_terminus` is granted when LoreRegistry confirms the player holds the `cartographer_complete` fragment (the Final Cartographer Chain completion reward).

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vptitle` | `vestigium.title` | List unlocked titles and set active title |
| `/vptitle <id>` | `vestigium.title` | Equip a specific title |
| `/vpstats` | `vestigium.stats` | View your stat summary |

---

## Notoriety System

Notoriety is a destructive-action accumulator, separate from faction reputation. It persists across logins and decays passively over time.

### Thresholds

| Score | Level | Merchant surcharge | Additional effects |
|---|---|---|---|
| 0–24 | §aClean | — | None |
| 25–49 | §eWanted | +10% | — |
| 50–74 | §6Infamous | +25% | Wandering Traders refuse business; some guild doors closed |
| 75–99 | §cNotorious | +50% | Iron golems aggro on sight; Pillager bounty hunters spawn every 10 min |
| 100+ | §4Most Wanted | +75% | Bounty hunters every 5 min; server-wide broadcast on crossing threshold |

### Triggers

| Action | Change |
|---|---|
| Killing a villager | +10 |
| PvP kill (overworld) | +15 |
| Breaking a village bell | +20 |

### Decay

−2 notoriety every **5 minutes** while online. Crosses back through thresholds with a notification message.

### Bounty Hunters

Pillager entities tagged with `vestigium:bounty_target` (target player UUID). Spawn 10 blocks away from the player at surface level. On death: drop a **Bounty Coin** (gold nugget, named item) and reduce the target player's notoriety by 5.

### Merchant Surcharge

When a player completes a villager trade, extra currency is silently deducted from their main inventory. If insufficient, the trade is cancelled with an explanation. Bulk (shift-click) trading is blocked for players above Clean level to prevent surcharge stacking.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vpnotoriety` | `vestigium.notoriety.use` | Show your own notoriety and effects |
| `/vpnotoriety check <player>` | `vestigium.notoriety.admin` | Check another player's notoriety |
| `/vpnotoriety clear <player>` | `vestigium.notoriety.admin` | Clear a player's notoriety to 0 |
| `/vpnotoriety add <player> <n>` | `vestigium.notoriety.admin` | Add notoriety to a player |

---

## Utility Items

Seven craftable/grantable tools with passive or active abilities. Each item is identified by a `vestigium:utility_item` PDC key on the ItemStack. Use `/vpitem give <id> [player]` (op-only) to distribute.

### Item Catalogue

| Item | Base Material | CMD | Ability |
|---|---|---|---|
| Soulbound Compass | Compass | 20001 | Right-click — points compass to last death location; shows distance on actionbar |
| Headlamp | Leather Helmet | 20002 | Passive — Night Vision while worn in helmet slot |
| Spelunker's Lantern | Torch | 20003 | Passive — Night Vision + FLAME particles while held in main hand |
| Cartographer's Lens | Filled Map | 20004 | Right-click — chat message with biome, Y, light level, and nearest structure (100-chunk scan) |
| Depth Charts | Paper | 20005 | Passive — actionbar with Y, biome, light level, and ore tier while held |
| Resonant Dowsing Rod | Blaze Rod | 20006 | Right-click — locates nearest Ancient City, Stronghold, or Trail Ruins; sets compass target; 30s cooldown stored in item PDC |
| Smoke Bomb | Egg | 20007 | Right-click — launches tagged Egg; on hit: SQUID_INK particles + Blindness II (3s) + Slowness I (5s) in 4-block radius |

### PDC Keys

| Key | Where | Type | Value |
|---|---|---|---|
| `vestigium:utility_item` | ItemStack | String | Item ID (e.g. `soulbound_compass`) |
| `vestigium:last_death_loc` | Player | String | `world,x,y,z` — written on `PlayerDeathEvent` |
| `vestigium:dowsing_cooldown` | ItemStack | Long | Unix timestamp (ms) of cooldown expiry |
| `vestigium:smoke_bomb_throw` | Projectile | String | Thrower UUID |

### Ore Tier Reference (Depth Charts / Cartographer's Lens)

| Y Range | Label |
|---|---|
| > 64 | Surface |
| 16 – 64 | Coal / Iron |
| −16 – 15 | Gold / Lapis / Diamond |
| < −16 | Deep (Netherite) |

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vpitem give <item> [player]` | `vestigium.item.admin` | Give a utility item to yourself or another player |

---

## PlaceholderAPI

| Placeholder | Value |
|---|---|
| `%vestigium_rep_<faction>%` | Player's reputation with a named faction |
