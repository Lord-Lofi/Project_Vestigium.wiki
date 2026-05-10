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
| `vp_achievements` | String (comma-delimited) | Unlocked achievement keys |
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

## Achievement Tree

`AchievementManager` checks 24 achievements split across six categories. Achievements are persisted to `vp_achievements` (comma-delimited String) in PDC and YAML backup, and unlock via PDC keys checked at join, on EntityDeath, and on EventBus events.

Legendary achievements broadcast server-wide on unlock. All achievements give an item reward; the item drops if the player's inventory is full.

### Exploration (5)

| Key | Display | Condition |
|---|---|---|
| `first_steps` | First Steps | 1 structure discovered |
| `pathfinder` | Pathfinder | 10 structures discovered |
| `cartographer` | Cartographer | 25 structures discovered |
| `grand_explorer` | Grand Explorer | 50 structures discovered |
| `territory_master` | Territory Master ⚡ | 100 structures (LEGENDARY) |

### Lore (5)

| Key | Display | Condition |
|---|---|---|
| `fragment_seeker` | Fragment Seeker | 5 lore fragments |
| `keeper_of_words` | Keeper of Words | 25 lore fragments |
| `grand_archivist` | Grand Archivist ⚡ | 100 lore fragments (LEGENDARY) |
| `cartographer_chain` | The Final Cartographer | Holds `cartographer_complete` fragment |
| `lore_witness` | Lore Witness | Holds `witness_complete` fragment |

### Combat (5)

| Key | Display | Condition |
|---|---|---|
| `warden_hunter` | Warden Hunter | 1 Named Warden killed |
| `warden_bane` | Warden Bane | 5 Named Wardens killed |
| `apex_hunter` | Apex Hunter | 3 unique Apex mob types killed |
| `apex_slayer` | Apex Slayer | 10 total Apex kills |
| `named_warden_bane` | Known By Name | Named Warden killed with PDC `vestigium:named_warden` set |

### Cataclysm (2)

| Key | Display | Condition |
|---|---|---|
| `storm_survivor` | Storm Survivor | 1 cataclysm survived |
| `cataclysm_veteran` | Cataclysm Veteran | 5 cataclysms survived |

### Dragon / End (2)

| Key | Display | Condition |
|---|---|---|
| `dragon_seal` | Dragon Seal | Holds `vestigium:dragon_seal` PDC String |
| `void_surveyor` | Void Surveyor ⚡ | 10+ structures + `convergence_complete` fragment (LEGENDARY) |

### Factions (3)

| Key | Display | Condition |
|---|---|---|
| `piglin_historian` | Piglin Historian | `vestigium:piglin_historian_count` ≥ 1 |
| `faction_ally` | Faction Ally | ≥ 100 reputation with any faction |
| `conclave_initiate` | Conclave Initiate | ≥ 200 CONCLAVE reputation |

### Legendary Summary

Four legendary achievements (`territory_master`, `grand_archivist`, `void_surveyor`, `the_terminus`) broadcast to the server on unlock and grant particularly rare reward items.

> `the_terminus` title is still granted by TitleManager and is separate from the `the_terminus` achievement.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vpachievements` | `vestigium.achievements.use` | List all unlocked achievements |
| `/vpachievements list` | `vestigium.achievements.use` | Same as above |
| `/vpachievements info <key>` | `vestigium.achievements.use` | Show description and unlock status for a specific achievement |

---

---

## Player Epitaphs & Echoes of the Dead

`PlayerEpitaphManager` runs two systems tied to the `PlayerDeathEvent`.

### Gravestones (Epitaphs)

An invulnerable, glowing, gravity-free ArmorStand is placed at the player's death location:
- Head slot: player skull (renders the dead player's skin face)
- Name tag: `§8✦ §7<PlayerName> §8fell here`
- Tagged with `vestigium:epitaph_owner` (STRING, owner UUID) for identification
- Persistent — survives chunk unloads and server restarts
- **Removal**: owner right-clicks the stand; ops with `vestigium.epitaph.admin` can remove any stand

If the player dies again before removing their previous grave, the old grave is automatically cleaned up.

### Echo of the Dead

A 4-tick repeating task samples each player's location into a 50-entry rolling deque (~10 seconds of history). On death, the snapshot is replayed at the death location as a `SOUL` particle silhouette — tracing the player's last moments — visible to any nearby player.

---

## Legacy Markers

`LegacyMarkerManager` hooks into `AchievementManager`. When a player earns any of the six **legendary** achievements **server-first**, a permanent glowing ArmorStand beacon is spawned at their location:
- Name tag: `§5✦ §d<Player> §5— §d<AchievementName>`
- Tagged with `vestigium:legacy_marker_key` (STRING, achievement key)
- Slow `END_ROD` particle halo ticks every second
- A server-wide broadcast announces the server-first

Records are persisted to `plugins/VestigiumPlayer/legacy_markers.yml`.

### Legendary Achievement Keys

`territory_master`, `grand_archivist`, `warden_bane`, `seal_collector`, `the_terminus`, `void_surveyor`

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vplegacy` | `vestigium.use` | List all server-first legacy records with player name and world location |

---

## Heraldry System

`HeraldryManager` — each player can design a personal heraldry sigil that is used to tint their gravestone glow, generate a personal banner, and identify them across the server.

### GUI — `/vpheraldry`

A 36-slot inventory GUI divided into three regions:

| Slots | Content |
|---|---|
| 0–15 | 16 DyeColor concrete swatches — click to select sigil color |
| 16–17 | Gray glass pane dividers |
| 18–27 | 10 symbol icons — click to select sigil symbol |
| 28–33 | Gray glass pane dividers |
| 34 | Live preview banner (appears once color + symbol are both set) |
| 35 | Gray glass pane filler |

Selections are saved immediately to player PDC on each click. Closing the GUI shows a reminder about `/vpheraldry banner`.

### Symbols

| Key | Pattern | Icon |
|---|---|---|
| `cross` | CROSS | Nether Star |
| `skull` | SKULL | Wither Skeleton Skull |
| `creeper` | CREEPER | Creeper Head |
| `flower` | FLOWER | Oxeye Daisy |
| `rhombus` | RHOMBUS | Diamond |
| `globe` | GLOBE | Filled Map |
| `mojang` | MOJANG | Paper |
| `straight_cross` | STRAIGHT_CROSS | Iron Bars |
| `piglin` | PIGLIN | Gold Ingot |
| `triangle` | TRIANGLE_BOTTOM | Totem of Undying |

### Heraldry Banners

`/vpheraldry banner` — generates a banner item using the player's selected color as the base material and a contrasting white or black sigil pattern on top. Identified by PDC `vestigium:heraldry_banner` (STRING, player UUID).

Light base colors (White, Light Gray, Yellow, Lime) use a black sigil; all others use white.

### Gravestone Integration

`PlayerEpitaphManager` reads the player's heraldry color on death and assigns the ArmorStand gravestone to a scoreboard team (`vep_<color>`) that tints the glow effect. If no heraldry is set, the stand glows white.

### PDC Keys

| Key | Type | Value |
|---|---|---|
| `vestigium:heraldry_color` | String | DyeColor name (e.g. `RED`) |
| `vestigium:heraldry_symbol` | String | Symbol key (e.g. `skull`) |
| `vestigium:heraldry_banner` | String | Owner player UUID (on the ItemStack) |

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vpheraldry` | `vestigium.use` | Open the heraldry design GUI |
| `/vpheraldry banner` | `vestigium.use` | Receive a heraldry banner item |

---

## PlaceholderAPI

| Placeholder | Value |
|---|---|
| `%vestigium_rep_<faction>%` | Player's reputation with a named faction |
