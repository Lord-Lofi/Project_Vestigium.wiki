# VestigiumQuests

Quest definitions, faction quests, multi-stage chains, daily repeatables, and seasonal quests.

---

## Quest Registry

Quests are defined in YAML files at `plugins/VestigiumQuests/quests/*.yml`. The registry loads all files on enable and seeds 42 defaults on first run covering all 7 factions plus neutral, chains, dailies, and seasonal quests.

### Quest YAML Format

```yaml
id: my_quest
name: My Quest
description: "Slay 5 zombies near the old ruins."
faction: cultist          # faction ID, or "neutral"
type: KILL                # KILL | COLLECT | EXPLORE | DELIVER | SURVIVE | LORE
targetId: zombie          # entity type, item material, structure ID, etc.
targetAmount: 5
minOmen: 0                # effective omen required to accept
maxOmen: 999              # effective omen cap (some quests only at low omen)
requiredSeason: ""        # blank = any season
repeatable: false
dailyCooldownHours: 0     # > 0 = daily repeatable
chainId: ""               # multi-stage chain ID
chainStage: 0             # position in chain (0-indexed)
rewards:
  shards: 50
  omenDelta: 10
  fragmentId: ""          # lore fragment to grant on completion
  titleId: ""             # title to unlock on completion
  reputationDeltas:
    cultist: 25
    villagers: -10
```

---

## Factions

| Faction ID | Name | Notes |
|---|---|---|
| `villagers` | Villagers | Village NPCs; reputation affects prices |
| `cultist` | The Cult | Hostile to Conclave |
| `conclave` | The Conclave | Research faction; lore-heavy |
| `mercenary` | Mercenaries | Contract quests, neutral |
| `drowned` | The Drowned | Ocean-aligned |
| `wanderers` | Wanderers | Traveling NPC faction |
| `neutral` | Neutral | No faction allegiance |

Faction reputation is stored per-player in PDC as `vestigium:rep_<factionId>` (INTEGER). Displayed via `%vestigium_rep_<faction>%` PlaceholderAPI.

---

## Quest Types and Tracking

| Type | Tracked By | EventBus / Bukkit Event |
|---|---|---|
| `KILL` | EntityDeathEvent | Bukkit |
| `COLLECT` | EntityPickupItemEvent | Bukkit |
| `EXPLORE` | PlayerMoveEvent + BlockStructureTag | Bukkit |
| `DELIVER` | PlayerInteractEntityEvent | Bukkit |
| `SURVIVE` | OmenThresholdEvent | EventBus |
| `LORE` | LoreFragmentGrantedEvent | EventBus |

---

## Multi-Stage Chains

Three built-in chains, each requiring completion of the previous stage:

| Chain | Stages | Faction |
|---|---|---|
| Mercenary Contract | 3 | mercenary |
| Cultist Initiation | 3 | cultist |
| Drowned Passage | 3 | drowned |

The Cartographer's Trail is a 2-stage chain in the quests system, separate from the 40-step [Final Cartographer Chain](VestigiumLore#final-cartographer-chain) in VestigiumLore.

---

## Daily Repeatables

Three daily quests with 24-hour cooldowns:

| Quest ID | Name | Type |
|---|---|---|
| `daily_patrol` | Daily Patrol | KILL |
| `daily_supply` | Supply Run | COLLECT |
| `daily_hunt` | Hunt Request | KILL |

---

## Seasonal Quests

One quest per season; only available during its season, expired automatically on `SeasonChangeEvent`:

| Quest ID | Season | Type |
|---|---|---|
| `seasonal_spring` | Spring | COLLECT |
| `seasonal_summer` | Summer | EXPLORE |
| `seasonal_autumn` | Autumn | KILL |
| `seasonal_winter` | Winter | SURVIVE |

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vquest list` | `vestigium.quest` | Show available quests |
| `/vquest accept <id>` | `vestigium.quest` | Accept a quest |
| `/vquest progress` | `vestigium.quest` | Show active quest progress |
| `/vquest abandon <id>` | `vestigium.quest` | Abandon an active quest |
