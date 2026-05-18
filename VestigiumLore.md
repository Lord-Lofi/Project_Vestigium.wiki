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

Three civilization cipher items, each with a distinct glyph language:

| Cipher | Item | Glyph Set | Civilization |
|---|---|---|---|
| `RESONANT` | Echo Shard | Runic — `ᚠᚢᚦᚩᚱᚳᚷᚹ…` | Sculk / Ancient City |
| `ANTECEDENT` | Amethyst Shard | Mathematical — `⊕∆∇∞∂⊛⋆…` | End / Antecedent |
| `TIDAL` | Nautilus Shell | Wave — `≈≋≃∿∽≀∫…` | Ocean / Drowned |

**Obtained via:** lore chain progression, quest rewards, rare mob drops (Warden 5%, Elder Guardian 3%, Wither Skeleton 2%), or admin `/vccipher give <player> <type>`.

### Overlapping Symbol System

Lore entries can contain sections in multiple scripts alongside a standard `main:` fallback. When a player reads a multi-script terminal:

- Each script section whose cipher they **hold** is rendered with a styled header and readable text.
- Each script section whose cipher they **lack** is rendered as its header + seeded garbled glyphs scaled to the text length — hinting that more content exists.
- If the player holds **all three ciphers** and the entry has a `combined:` section, that unified transcription is shown instead.

### Lore YAML Multi-Script Format

```yaml
main: |
  Brief stub shown when no relevant cipher is held.

resonant: |
  Text readable with the Resonant Cipher.

tidal: |
  Text readable with the Tidal Cipher.

antecedent: |
  Text readable with the Antecedent Cipher.

combined: |
  Full unified text shown only when all three ciphers are held.
```

Entries without any cipher sub-sections fall back to the original binary gate behaviour (single cipher required, full `main:` text delivered).

### Current Multi-Script Entries

| Lore Key | Scripts Present |
|---|---|
| `deep_archive_alpha` | resonant + tidal + antecedent + combined |
| `antecedent_vault` | antecedent + resonant |
| `ancient_guardian_chamber` | resonant |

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

## Resonant Terminals & End Archive Terminals

`TerminalManager` — physical lore access points built on vanilla **Lectern** blocks tagged with Vestigium PDC. When a player right-clicks a tagged lectern, lore is delivered and a terminal fragment is granted, subject to a **10-minute per-player per-terminal cooldown**.

### Terminal Types

| Type | Key | Cipher Required | Particle | Sound | Default Locations |
|---|---|---|---|---|---|
| `RESONANT` | `resonant_archive` | Echo Shard | SCULK_SOUL | `BLOCK_SCULK_SHRIEKER_SHRIEK` | Ancient Cities |
| `END_ARCHIVE` | `end_archive` | Amethyst Shard | END_ROD | `BLOCK_AMETHYST_BLOCK_CHIME` | End Observatories |
| `NETHER_CAMP` | `nether_camp` | Nautilus Shell | SOUL_FIRE_FLAME | `BLOCK_SOUL_SAND_STEP` | Nether Expedition Sites |

### How Terminals Work

1. Player right-clicks a tagged lectern (main hand only; event cancelled — no vanilla lectern GUI)
2. `TerminalManager` reads `vestigium:terminal_type` and `vestigium:terminal_lore` from the Lectern tile entity PDC
3. If the player lacks the cipher item in their inventory → sends the type's "no cipher" message
4. If the cooldown has not expired → silent early exit
5. Otherwise: delivers lore from `LoreRegistry.getLoreContent(loreKey, "main")`, grants fragment `<lore_key>_terminal`, starts the cooldown

Tags are stored on the **Lectern tile entity** PDC, so they persist to disk automatically with the chunk.

### Cooldown Key

`<playerUUID>:<world>:<x>:<y>:<z>` — stored in a per-session in-memory map. Resets on server restart.

### Auto-Spawning (`TerminalAutoSpawner`)

Listens on `ChunkLoadEvent`. Each time a chunk loads in a NORMAL or THE_END world, `world.getStructures()` is called for the chunk center. If an **Ancient City** or **End City** is present and has not been processed this session:

1. Scans ±16 blocks of the structure center for an already-tagged lectern — if found, done
2. Tags the nearest untagged vanilla lectern in range
3. If no lectern exists: places one on the highest solid surface at the structure center

Per-structure key format: `<world>:<minX>:<minZ>` — processed at most once per session.

### Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/vcterminal set <type> <lore_key>` | `vestigium.terminal.admin` | Tag the lectern you are looking at |
| `/vcterminal clear` | `vestigium.terminal.admin` | Remove tags from the lectern you are looking at |
| `/vcterminal info` | `vestigium.terminal.admin` | Show the type and lore key of the lectern you are looking at |
| `/vcterminal give <type> <lore_key> [player]` | `vestigium.terminal.admin` | Give a terminal designator item stamped with type + lore key |

### Terminal Designator Items

Each terminal type has a physical designator item with a reserved CMD slot for the resource pack:

| Type | Base Material | CMD |
|---|---|---|
| `resonant` | Echo Shard | 40001 |
| `end` | Amethyst Shard | 40002 |
| `nether` | Nautilus Shell | 40003 |

Hold the designator and right-click any Lectern to instantly register it — type and lore key are embedded in the item's PDC (`vestigium:terminal_designator_type` / `vestigium:terminal_designator_lore`). The item is not consumed.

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
