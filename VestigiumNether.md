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

### Fortress Protocol Achievement (Stub)

The first time a player satisfies all conditions, `vestigium:fortress_protocol_achieved` (BYTE) is set in their PDC and a flavour message is sent. This PDC flag is the hook for the Fortress Protocol entry in the full Achievement Tree (not yet implemented).
