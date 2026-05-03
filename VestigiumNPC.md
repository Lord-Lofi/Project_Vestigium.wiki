# VestigiumNPC

Special story NPCs, traveling characters with relocation schedules, persistent villager memory, and the Doppelganger system.

---

## Special NPCs

Four unique NPC types managed by `SpecialNPCManager`:

### The Ferryman

Spawns near a player when their health drops below 4 hearts (8 HP). Stationary Villager (`setAI(false)`) tagged `special_npc_type = "FERRYMAN"`. Offers to preserve the player's inventory on death in exchange for rare currency. Despawns automatically if the player recovers above 12 HP.

- At most one Ferryman per player (checked with `hasFerrymanNearby()`)
- Check interval: every 5 seconds (100 ticks)
- Does not spawn in protected regions

### Grave Robbers

Spawn at the player's death location after `PlayerDeathEvent`. 2–3 Zombie entities, each auto-despawning after **5 minutes** if the player hasn't retrieved their loot first. Tagged `special_npc_type = "GRAVE_ROBBER"`.

### The Pale Wanderer

Silent Villager with no name tag visible. Invulnerable, always leads, never attacks. Spawned by `SpecialNPCManager.spawnPaleWanderer(location)`, which is called by `StructureNPCSpawner` via the EventBus when an undiscovered structure is generated. Appears 20–50 blocks away from the structure.

### The Collector

A single server-wide Villager that roams the world gathering rare items. `MaintainCollector()` runs every 10 hours (36,000 ticks): if the Collector's entity is gone (killed or unloaded permanently), a new one spawns near a random online player, 200–600 blocks away. Can be traded with or killed for loot.

---

## Traveling NPCs

`TravelingNPCManager` runs two repeating tasks:
- **Relocate task** — moves Scholar, Archivist, and Delver NPCs every 3 real days
- **Spawn task** — checks spawn conditions for all 8 NPC types

### Traveling NPC Types and Caps

| Type | Max Instances | Notes |
|---|---|---|
| Traveling Scholar | 1 | Offers lore exchanges |
| Archivist | 1 | Sells rare documents |
| Oracle | 1 | Cryptic omen hints |
| Chronicler | 1 | Records player deeds |
| Delver | 1 | Provides structure hints |
| Rival Adventurer | 3 | Hostile after provocation |
| Refugee | 5 | Follows player from danger zones |
| Stray Child | 3 | Leads to hidden items |
| Pearl Diver | 2 | Ocean trade routes |

**Nomadic Clans** are spawned as a group on `SeasonChangeEvent` — roving bands that travel together across the world.

---

## Villager Memory

`VillagerMemoryManager` gives every Villager a per-player relationship tier, stored in the Villager's PDC as `vestigium:vvm_dialogue_{playerUUID}`.

### Tiers

| Tier | Name | Price Multiplier | Unlock Condition |
|---|---|---|---|
| 0 | Stranger | 1.0× | Default |
| 1 | Acquaintance | 0.9× | 5 completed trades |
| 2 | Trusted | 0.8× | 20 trades OR player defended the villager |
| 3 | Ally | 0.7× | 50 trades AND defended AND never abandoned |

Higher tiers also unlock additional dialogue options and quest availability. Tier 3 (Ally) unlocks the most detailed lore dialogue.

---

## Doppelganger

`DoppelgangerManager` may spawn a Doppelganger once per hour (15% chance per check) while no other Doppelganger is active.

### Behaviour

1. **Passive phase (30 min)** — copies the skin and name of a random offline player. Wanders near the target player. Target player sees a "familiar" stranger.
2. **Escalation** — after 30 min, becomes hostile and attacks the target player.
3. **Despawn** — if the target player logs out while the Doppelganger is active, it immediately despawns.

### Drops

| Item | Note |
|---|---|
| GLASS named "Soul Mirror" | Thematic only — no artifact PDC tag |
| GOLDEN_HELMET named "Hollow Crown" | Thematic only — no artifact PDC tag |

These items are deliberately not functional artifacts. VestigiumNPC does not depend on VestigiumMagic, so cross-plugin item abilities are not possible without adding that dependency.

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vnpc reload` | `vestigium.npc.admin` | Reload NPC spawn configs |
