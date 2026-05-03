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

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vlore <key>` | `vestigium.lore` | Read a lore entry you've already collected |
| `/vlore list` | `vestigium.lore` | List all collected lore fragments |
