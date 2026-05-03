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

## PlaceholderAPI

| Placeholder | Value |
|---|---|
| `%vestigium_rep_<faction>%` | Player's reputation with a named faction |
