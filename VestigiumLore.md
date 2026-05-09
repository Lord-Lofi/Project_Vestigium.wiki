# VestigiumLore

Lore delivery to players, the cipher fragment system, and the Final Cartographer Chain — a 40-step hidden quest that spans the entire server history.

---

## Lore Delivery

`LoreDeliveryManager` is triggered by `StructureNPCSpawner` (via EventBus) when a player enters a structure that has a `loreKey`. It:

1. Looks up the lore text from `LoreRegistry` by key
2. Sends the text to the player in chat (formatted as an in-world journal entry)
3. Calls `LoreRegistry.grantFragment(player, fragmentId)`, which fires `LoreFragmentGrantedEvent` on the EventBus

This chain means structure discovery → lore delivery → fragment grant → quest/stat updates → title checks all happen automatically without any module needing to know about the others.

---

## Cipher Fragments

The cipher system gates access to the deepest lore content. Some lore entries require the player to hold a specific cipher fragment before the full text is revealed.

Example: `antecedent_vault.yml` requires the `antecedent_cipher` fragment. Players without it see only the sealed-vault message.

`CipherManager` tracks which fragments have cipher prerequisites and enforces the gate in `LoreDeliveryManager`.

---

## Final Cartographer Chain

A 40-step hidden quest chain telling the story of an unnamed Cartographer who mapped the world before vanishing. Steps are unlocked sequentially — each step is only available after the previous is complete.

### Act Structure

| Act | Steps | Theme |
|---|---|---|
| I — Survey | 0–9 | Finding the trail, early waystones |
| II — Census | 10–19 | The populated world, faction records |
| III — Descent | 20–29 | Going deeper, darker finds |
| IV — Return | 30–39 | The final path, the Terminus |

### Step Gates

Each step can gate on any combination of:

| Gate | Field | Notes |
|---|---|---|
| Structure visit | `triggerStructureId` | Required — step activates on entering this structure |
| Lore fragment | `requiredFragment` | Player must already hold this fragment |
| Season | `requiredSeason` | Optional — blank means any season |
| Min omen | `minOmen` | Effective omen must be ≥ this value |
| Max omen | `maxOmen` | Effective omen must be ≤ this value (rare — some steps need calm) |
| Boss kill | `requiresBossKill` | Player must have killed ≥ `bossKillThreshold` Named Wardens |

### The Terminus (Step 39)

- Structure: `cartographer_terminus`
- Requires fragment: `cartographer_penultimate`
- Requires omen ≥ 800
- Grants fragment: `cartographer_complete` on completion
- The `cartographer_complete` fragment unlocks the `the_terminus` title in `TitleManager`

### Content Status

Steps 0 and 39 reference the two seeded structure IDs (`cartographer_waystone_1` and `cartographer_terminus`). **Steps 1–38 reference 38 structure IDs that do not yet have schematics built in-world.** These need to be constructed with WorldEdit and exported to `plugins/VestigiumStructures/schematics/`.

---

## Campfire Stories

`CampfireStoriesManager` — when 2+ players gather within 5 blocks of a lit campfire (regular or soul) during night (game-time 13 000–23 000), one of 20 atmospheric Antecedent lore stories is delivered to the group in chat with a quiet fire-ambient sound.

- Checked every 60 ticks (3 seconds)
- Per-campfire cooldown: 10 minutes
- Stories are self-contained flavour text — they do not grant fragments or require any prior progress

---

## Message in a Bottle

`MessageInABottleManager` — players walking along beach biomes (beach, snowy_beach, stony_shore) at the waterline (Y 60–66) have a 0.4% chance per block-change step to find a sealed bottle containing a procedurally generated Antecedent expedition note.

- 45-minute per-player cooldown between discoveries
- Item: Glass Bottle (`§bSealed Bottle`), PDC `vestigium:message_bottle`
- Content: one of 12 message templates filled with a random expedition author name and day count
- Drops naturally at the player's feet (not added to inventory directly)

---

## Server Memory Tome

`ServerMemoryTome` auto-logs world events to a rolling 100-entry log (`plugins/VestigiumLore/memory_log.yml`). The tome book (obtained via `/vctome`) displays the last 20 events alongside current omen score, season, tidal phase, and faction health.

### Logged Events

| Source | Entry |
|---|---|
| `CataclysmStartEvent` | "A [type] cataclysm has begun." |
| `CataclysmEndEvent` | "[type] ended — stopped by the players / ran its course." |
| `LoreFragmentGrantedEvent` | "A lore fragment was uncovered: [id]." |
| `OmenThresholdEvent` (ascending) | "Omen crossed [N] — [label]." |
| `SeasonChangeEvent` | "The season turned to [Season]." |
| `WorldBossSpawnEvent` | "A world boss emerged: [type]." |

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vctome` | `vestigium.use` | Obtain a Server Memory Tome |
| `/vctome give <player>` | `vestigium.tome.admin` | Give a tome to another player |

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vlore <key>` | `vestigium.lore` | Read a lore entry you've already collected |
| `/vlore list` | `vestigium.lore` | List all collected lore fragments |
