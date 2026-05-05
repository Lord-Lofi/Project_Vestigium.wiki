# VestigiumNether

Nether-specific atmosphere, soul storm events, and custom Nether mob behaviour.

---

## Nether Atmosphere

`NetherAtmosphereManager` applies Nether-specific ambient effects for players in the Nether dimension (`World.Environment.NETHER`):
- Ember particle drift in open Nether areas
- Heightened ambient audio near lava seas
- Soul sand valley biome gets additional soul flame particles

---

## Soul Storm

`SoulStormManager` manages the Soul Storm event — a periodic Nether-wide event that temporarily buffs undead mobs and damages unprotected players.

### Trigger

Soul Storms are triggered:
- Randomly on a weighted schedule (roughly once per real-world day of Nether activity)
- Manually via admin command
- On `CataclysmEndEvent` if the cataclysm was Nether-based

### Effects

- All skeletons and zombies in the Nether gain +20% speed and +10% damage for the storm's duration
- Unprotected players (no Nether-specific armour enchantment) take 0.5 damage per second
- Soul sand valley biome: soul flame columns spawn around players
- Ends after 5 minutes or when omen drops below 300

Storm state is tracked in a stored `BukkitRunnable` field, cancelled on shutdown.

---

## Nether Mob Variants

Seven rare variants of naturally-spawning Nether mobs. All tagged via PDC `vestigium:nether_mob_variant`.

| Variant ID | Base Mob | Chance | Spawn Condition | Behaviour |
|---|---|---|---|---|
| `ancient_ghast` | Ghast | 0.5% | Any Nether biome | Triple HP, glowing; drops 2 blaze rods + 4 nether brick; +10 omen on kill |
| `corrupted_piglin` | Piglin | 2% | Any Nether biome | Applies Wither I (4s) on hit; drops soul sand |
| `wither_remnant` | Wither Skeleton | 1% | Any Nether biome | +50% HP; on death: wither cloud damages nearby players, 10% skull drop |
| `soul_touched_skeleton` | Skeleton | 5% | Soul Sand Valley only | Glowing; on death: soul flame particle burst + drops soul sand |
| `warped_stalker` | Enderman | 5% | Warped Forest only | +20% movement speed |
| `pack_hoglin` | Hoglin | 15% | Any Nether biome | +15% damage per hit when 3+ hoglins within 8 blocks |
| `magma_brute` | Magma Cube (size 3) | 3% | Any Nether biome | Spawns 1 extra small magma cube on death (4 total instead of vanilla 3) |

---

## Wither Skeleton Behavioral Response

Players who stand **completely still** near a registered Nether terminal for **15 seconds** without taking any damage cause nearby Wither Skeletons to drop their target — a passive ignore state.

### Conditions (all must hold)

| Condition | Value |
|---|---|
| No X/Z movement | 15 continuous seconds |
| No incoming damage | 5-second combat cooldown |
| Near a Nether terminal | Within 20 blocks of any registered terminal |
| Wither skeleton scan radius | 25 blocks |

Any movement or incoming hit resets the stillness window immediately. The ignore state re-evaluates every second; skeletons that acquire a new target mid-stillness will be cleared again on the next tick.

### Nether Terminals

Terminals are admin-placed location anchors persisted to `plugins/VestigiumNether/terminals.yml`. They represent Antecedent expedition-camp structures (full Lore terminal implementation pending `VestigiumLore`).

| Command | Permission | Description |
|---|---|---|
| `/vnnether terminal set` | `vestigium.nether.admin` | Register a terminal at your current block |
| `/vnnether terminal remove` | `vestigium.nether.admin` | Remove the nearest terminal within 3 blocks |
| `/vnnether terminal list` | `vestigium.nether.admin` | List all registered terminals |

---

## Bastion Politics

`BastionPoliticsManager` adds a faction-diplomacy layer to Nether bastion remnants.

### Piglin Lords

One **Piglin Lord** (named Overlord) spawns near each active bastion remnant. Lords are:
- Persistent (no despawn), immune to zombification, 40 HP
- Spawned on demand when a player comes within **80 blocks** of a bastion (checked at most once per 30 seconds per player)
- Respawned automatically after death on next player visit
- Tagged via PDC `vestigium:piglin_lord` (value = bastion key)

Lord names cycle deterministically from a pool of five (`Overlord Grun'zal`, `Vak'sha`, `Thrak`, `Mog'rul`, `Zhargun`) based on the bastion's grid position.

### Bartering — Reputation and Quests

Each barter with a Piglin Lord awards **+30 PIGLINS faction reputation** via `ReputationAPI`. When rep crosses a multiple of 100, `FactionQuestDispenser` automatically offers a Piglin quest. At first safe passage (5th barter), the `piglin_expedition_log_main` lore fragment is also granted.

### Bartering for Safe Passage

Players who barter with a Piglin Lord **5 times** receive a **Safe Passage Token**:

| Trade count | Feedback |
|---|---|
| 1–4 | Actionbar: `<Lord> regards you. (N/5 trades)` |
| 5 | Token granted, message sent |

### Safe Passage Token

- Material: Gold Nugget, CMD `20008`
- Lore: lord name, bastion key
- PDC: `vestigium:safe_passage_bastion` = bastion key

While a token is in the player's **storage inventory**, all Piglins and Piglin Brutes within **80 blocks of that bastion's lord spawn** will not target the token holder. Protection is per-bastion — a token from one bastion does not affect another.

### Piglin Historian Achievement (Stub)

The first time a player earns a Safe Passage Token, `vestigium:piglin_historian_count` (INTEGER) in their PDC is incremented and a flavour message is sent. This is the hook for the Piglin Historian achievement in the full Achievement Tree (not yet implemented).

### Persistence

Barter counts and lord spawn locations are persisted to `plugins/VestigiumNether/bastion_politics.yml`. Lord locations survive restarts so token protection remains valid even before a lord has re-spawned.

---

### Fortress Protocol Achievement (Stub)

The first time a player satisfies all conditions, `vestigium:fortress_protocol_achieved` (BYTE) is set in their PDC and a flavour message is sent. This PDC flag is the hook for the Fortress Protocol entry in the full Achievement Tree (not yet implemented).

---

## Piglin Faction Quests

Quest chain managed by `VestigiumQuests` / `QuestRegistry`, dispatched via `FactionQuestDispenser` on PIGLINS reputation thresholds. Reputation is earned through lord barters in `BastionPoliticsManager`.

### Quest Chain

| ID | Type | Target | Count | Prerequisite | Rep | Notes |
|---|---|---|---|---|---|---|
| `piglin_golden_offering` | COLLECT | GOLD_INGOT | 8 | — | +60 | Entry quest |
| `piglin_brute_trial` | KILL | PIGLIN_BRUTE | 5 | golden_offering | +80 | Grants `piglin_expedition_log_main` fragment |
| `piglin_relic_recovery` | COLLECT | GOLDEN_SWORD | 3 | brute_trial | +100 | Grants `piglin_golden_directive_main` fragment |
| `piglin_historian_vigil` | SURVIVE | omen_300 | 1 | relic_recovery | +200 | min_omen 200 |
| `piglin_expedition_search` | EXPLORE | `piglin_expedition_camp` | 1 | golden_offering | +100 | Side quest — requires expedition camp structures (pending) |
| `piglin_gold_tithe_daily` | COLLECT | GOLD_INGOT | 4 | — | +25 | Repeatable daily |

### Cross-reference

`conclave_piglin_record` (faction: conclave) is a LORE quest requiring 2 fragments starting with `piglin_` — automatically satisfied after completing `piglin_relic_recovery` since both fragments are granted as chain rewards. Prerequisite: `piglin_relic_recovery`.

### Lore Fragments

| Fragment ID | Source | Structure |
|---|---|---|
| `piglin_expedition_log_main` | Completing `piglin_brute_trial` / first safe passage | `piglin_expedition_log` |
| `piglin_golden_directive_main` | Completing `piglin_relic_recovery` | `piglin_golden_directive` |

Both lore YAML files are bundled in `VestigiumLib/resources/lore/` and extracted to `plugins/VestigiumLib/lore/` on first boot.
