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

| Type | Max | Notes |
|---|---|---|
| Traveling Scholar | 1 | Relocates every 3 days; offers lore exchanges |
| Archivist | 1 | Relocates every 3 days; sells rare documents |
| Oracle | 1 | Cryptic omen hints |
| Chronicler | 1 | Delivers 3 recent server events from VestigiumLore memory log |
| Delver | 1 | Relocates every 3 days; provides structure hints |
| Rival Adventurer | 3 | Hostile after provocation |
| Refugee | 5 | Follows player from danger zones |
| Stray Child | 3 | Leads to hidden items |
| Pearl Diver | 2 | Ocean trade routes |
| Hermit | 2 | Cryptic messages + 20% titan bone gift |
| Mercenary Post | 3 | Hireable escort (costs shards) |
| Exiled Mage | 2 | Curses or cleanses Vestigium gear |
| Last Resonant | 1 | Spawns only in DEEP_DARK; most powerful quest giver |
| Ore Broker | 2 | Native merchant GUI with ore trades |
| Trapped Miner | 1 | One-shot rescue → ore reward; despawns after rescue |
| Crystal Hermit | 1 | Titan Bone → amethyst exchange |
| Vein Whisperer | 2 | Ore direction hints via block scan |
| Lore Scholar | 1 | Compares civilization fragments; grants lore reward for 2+ |

**Nomadic Clans** are spawned as a group on `SeasonChangeEvent` — roving bands that travel together across the world.

---

## NPC Interaction Behaviors

`TravelingNPCBehaviorManager` listens for `PlayerInteractEntityEvent` on Villager entities carrying a `vestigium:npc_type` PDC STRING. All interactions cancel the default trade UI and route to type-specific handlers.

### The Chronicler

Reads `plugins/VestigiumLore/server_memory.yml` and delivers the **3 most recent entries** as narrative chat lines. Per-player **5-minute cooldown** stored in `vestigium:chronicler_cd` LONG player PDC.

### The Last Resonant

Appears only in the **Deep Dark biome** (spawned via `deepDarkLocation()` which scans Y -40 to -58 for `DEEP_DARK` biome). On first meeting: 5-message dramatic introduction delivered over 8 seconds; sets `vestigium:last_resonant_met` BYTE and `vestigium:quest_last_resonant = "stage_0"` in player PDC. Subsequent visits deliver stage-aware dialogue.

### Hermit

Sends a random cryptic message (8-line pool). **20% chance** of giving a random Titan Bone. **20-min cooldown** in `vestigium:hermit_cd` LONG player PDC.

### Mercenary Post

**Cost:** 5 Vestige Shards consumed from inventory.

Spawns a Zombie escort ("Hired Blade") with 40 HP and iron gear. A **20-tick task** runs for all online players:
- Finds nearest hostile within 12 blocks of the player → `setTarget()`
- If no hostile and distance > 8 blocks → `getPathfinder().moveTo(player, 0.85)`
- Auto-dismisses after **10 minutes** or when entity dies

`EntityTargetLivingEntityEvent` prevents the mercenary from attacking its owner.

**PDC keys (player):** `vestigium:hired_mercenary` STRING (entity UUID), `vestigium:merc_expire` LONG.  
**PDC keys (zombie):** `vestigium:mercenary_owner` STRING (player UUID).

| Command | Permission | Description |
|---|---|---|
| `/vcmage dismiss` | — | Release your hired mercenary early |

### Exiled Mage

Hold a **Vestigium-tagged item** in the main hand, then right-click:

| Held item | Effect | Cost |
|---|---|---|
| Vestigium gear (not cursed) | Adds `vestigium:cursed` BYTE PDC + `§4Cursed` lore; applies Darkness 3s | 3 shards |
| Vestigium gear (already cursed) | Removes `vestigium:cursed` PDC + lore line; ENCHANT particles | 8 shards |

Holding nothing or a non-Vestigium item shows the help menu.

### Ore Broker

Opens a **native merchant GUI** (`Player.openMerchant()`) with 5 offers:

| Ingredients | Result |
|---|---|
| 4× Raw Iron + 1× Emerald | 8× Iron Ingot |
| 3× Raw Gold + 1× Emerald | 6× Gold Ingot |
| 8× Coal | 2× Emerald |
| 1× Diamond + 3× Emerald | 2× Diamond |
| 16× Lapis Lazuli | 3× Emerald |

### Trapped Miner

**One-shot interaction.** Right-click delivers **4–8 random ore items** (iron, gold, coal, copper, lapis, redstone) from a fixed pool. The NPC despawns immediately after rescue. Actionbar confirmation shown to the player.

### Crystal Hermit

Hold a **Titan Bone** (`vestigium:titan_bone` PDC) in the main hand. The bone is consumed and a random amethyst reward is given (Amethyst Block, 6× Amethyst Shard, or Spyglass). **15-min cooldown** in `vestigium:crystal_hermit_cd` LONG player PDC.

### Vein Whisperer

Scans a **20-block radius** (every-2-block step) around the player for priority ores: Diamond, Emerald, Gold, Iron, Ancient Debris (deepslate variants included). Reports the nearest ore type and cardinal direction as an **actionbar message**. **2-min cooldown** in `vestigium:vein_whisperer_cd` LONG player PDC.

### Lore Scholar (Comparative)

Checks the player's lore fragment coverage across three civilisations:
- **Resonant**: `deep_archive_alpha_main` or `ancient_guardian_chamber_main`
- **Antecedent**: `antecedent_vault_main`
- **Tidal**: `ancient_guardian_chamber_combined`

| Coverage | Outcome |
|---|---|
| 2+ civilisations | Grants `scholar_comparative_insight` lore fragment; ENCHANT particles; **10-min cooldown** |
| 1 civilisation | Hints to seek the other two terminal networks |
| 0 | Directs player to find old terminals |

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

---

## Bounty Board System

`BountyBoardManager` — physical in-world sign boards registered at villages, mercenary posts, and bandit camps. Each board holds up to 4 contracts that refresh every 20 minutes.

### Board Types

| Type | Contract Pool |
|---|---|
| `VILLAGE` | Food collection (wheat, bread, carrot, potato) + undead/pillager kill contracts |
| `MERCENARY_POST` | Elite kill contracts (pillager, witch, enderman, spider) + nether material collection |
| `BANDIT_CAMP` | Rival kills + gunpowder/arrow collection; rewards in Gold Ingots instead of Emeralds |

### Contract Lifecycle

1. Admin registers a sign block as a board via `/vcbounty board place <type>`
2. Board generates 4 random contracts from its pool on load; refreshes every 20 minutes
3. Player right-clicks the sign to view available contracts
4. `/vcbounty take <1–4>` accepts a contract and issues a **Contract Note** (Written Book) with task, quantity, and reward
5. **KILL contracts** — progress tracked via `EntityDeathEvent`; actionbar shows kills remaining
6. **COLLECT contracts** — right-click the board while holding the required items; items are auto-consumed on completion
7. `/vcbounty abandon` drops the active contract; `/vcbounty status` shows current progress

### Famine Mechanic

When the server omen descends through threshold 200, all boards inject an **Emergency Harvest** contract (collect 4× Bread, reward 8× Emerald). Completions aggregate into a server-wide pool. When the pool reaches 200 units the famine ends: contracts are removed and omen is reduced by 30. The famine also clears automatically if omen ascends through threshold 400.

### Persistence

Board locations stored in `plugins/VestigiumNPC/bounty_boards.yml` as `world:x:y:z` keys. Active player contracts and kill progress are in-memory only and reset on server restart.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vcbounty take <1–4>` | — | Accept a contract from the last viewed board |
| `/vcbounty abandon` | — | Drop your active contract |
| `/vcbounty status` | — | Show current contract progress |
| `/vcbounty board place <type>` | `vestigium.bounty.admin` | Register the sign you are looking at as a board |
| `/vcbounty board remove` | `vestigium.bounty.admin` | Remove the board registration from the sign you are looking at |

---

## Dialogue Tree System

`DialogueManager` manages multi-step dialogue sessions between players and any Villager entity.

### How It Works

A session advances one node per right-click via `startOrAdvance()`. Sessions expire after **30 seconds** of inactivity. When a player right-clicks a standard (non-NPC-type) Villager, a tier-aware greeting tree is built from `VillagerMemoryManager.getDialogueTier()` and delivered.

### Tree Structure

| Component | Description |
|---|---|
| `DialogueTree` | Immutable tree of named `DialogueNode`s; has a root key |
| `DialogueNode` | One step in the conversation; returns a `DialogueStep` |
| `DialogueStep` | Contains message lines + next node key (or `null` for terminal) |

`DialogueTree.builder(rootKey)` provides a fluent builder. Trees are created per-interaction and not cached.

### Tier-Aware Greetings

| Tier | Opening | Discount |
|---|---|---|
| 0 | "§7\"...\"" | none |
| 1 | "Ah, you again. I remember." | 10% |
| 2 | "Good to see you again, friend." | 20% |
| 3 | "My door is always open to you, old ally." | 30% |

---

## Village Politics

`VillagePoliticsManager` adds proximity-based rivalry between registered villages, affecting iron golem patrol routes and trade standing.

### Villages

Admin registers in-world positions as named villages. A village is active once registered — it has no physical block requirement.

| Command | Permission | Description |
|---|---|---|
| `/vcpolitics village add <id> [name...]` | `vestigium.npc.admin` | Register a village at your location |
| `/vcpolitics village remove <id>` | `vestigium.npc.admin` | Deregister a village |
| `/vcpolitics village list` | `vestigium.npc.admin` | List all registered villages |
| `/vcpolitics rivals` | `vestigium.npc.admin` | Show all rivalry pairs |
| `/vcpolitics status [player]` | `vestigium.npc.admin` | Show a player's loyalty/enemy flags |

Persistence: `plugins/VestigiumNPC/village_politics.yml`.

### Rivalry Detection

Two villages are rivals when they are within **500 blocks** of each other in the same world. This is computed **inline** on each call to `getRivals()` — never cached.

### Iron Golem Patrol Nudge

A 200-tick repeating task (10 seconds) scans iron golems within **64 blocks** of each village center. For each golem, there is a **15% chance** per cycle that it is nudged **40% of the way** toward a rival village (capped at 80-block movement), using `Pathfinder.moveTo()`. Vanilla AI takes over after the first move goal is queued.

### Trade Standing

On `PlayerInteractEntityEvent` against a non-NPC Villager, the system checks which village that Villager is nearest to (within `VILLAGE_RADIUS = 100` blocks):

| Condition | Effect |
|---|---|
| Player has traded ≥ 5 times at this village | Marked **loyal** (`vestigium:vp_loyal` = village id) |
| Player is loyal to a rival village | Marked as **enemy** (`vestigium:vp_enemy_{id}` = 1) |

Enemies are refused normal dialogue: `VillagerMemoryManager.getDialogueTier()` returns 0 (Stranger) when the player is flagged as enemy of the villager's village.

### PDC Keys (Player)

| Key | Type | Content |
|---|---|---|
| `vestigium:vp_tc_{villageId}` | INTEGER | Trade count at this village |
| `vestigium:vp_loyal` | STRING | Village id the player is loyal to |
| `vestigium:vp_enemy_{villageId}` | BYTE | Set to 1 when player is an enemy |

---

## Spy Network

`SpyNetworkManager` — players pay **15 Vestige Shards** to an Informant NPC and name a target player; **60 seconds later** they receive the target's chunk coordinates and biome (current if online, last-known if offline).

### Informant NPC

A `WanderingTrader` tagged with `vestigium:spy_contact` (BYTE). Stationary, invulnerable, persistent, named `§8§lInformant`. Placed by admins via `/vcspy spawn`.

### Interaction Flow

1. Right-click Informant → cooldown and shard check
2. If passed: player types target name in chat (intercepted at LOWEST priority)
3. Shards consumed, **30-minute cooldown** set in `vestigium:spy_contact_cd` LONG
4. After 60 seconds (`REPORT_DELAY = 60 × 20 ticks`): report delivered

### Report Content

| Target State | Report |
|---|---|
| Online | Chunk X/Z + world + current biome |
| Offline | Last-known chunk X/Z + world (from `vestigium:last_known_loc` written on quit) |
| Unknown | "I couldn't find anyone by that name." |

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vcspy spawn` | `vestigium.spy.admin` | Spawn an Informant NPC at your location |
| `/vcspy remove` | `vestigium.spy.admin` | Remove the nearest Informant within 5 blocks |
| `/vcspy list` | `vestigium.spy.admin` | List all Informant locations across worlds |

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vcbounty take <1–4>` | `vestigium.use` | Accept a bounty contract |
| `/vcbounty abandon` | `vestigium.use` | Drop active contract |
| `/vcbounty status` | `vestigium.use` | Show contract progress |
| `/vcbounty board place <type>` | `vestigium.bounty.admin` | Register a board |
| `/vcbounty board remove` | `vestigium.bounty.admin` | Remove board registration |
| `/vcmage dismiss` | `vestigium.use` | Dismiss hired mercenary |
| `/vcspy spawn` | `vestigium.spy.admin` | Spawn Informant NPC |
| `/vcspy remove` | `vestigium.spy.admin` | Remove nearest Informant |
| `/vcspy list` | `vestigium.spy.admin` | List all Informants |
| `/vcpolitics village add\|remove\|list` | `vestigium.npc.admin` | Manage village registry |
| `/vcpolitics rivals` | `vestigium.npc.admin` | Show rivalry pairs |
| `/vcpolitics status [player]` | `vestigium.npc.admin` | Show player standing |
