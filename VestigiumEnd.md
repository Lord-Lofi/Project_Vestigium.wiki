# VestigiumEnd

End dimension mechanics: void corruption spread, dragon echo events, and End-specific mob variants.

---

## Void Corruption

`VoidCorruptionManager` tracks corruption spread across End islands. Corruption originates from the main End island and spreads outward when omen is high.

### Spread Rules

- Corruption checks run on an async task (stored field, cancelled on shutdown)
- Each tick samples loaded End chunks; 5% spread chance per adjacent chunk when omen ≥ 600
- Corrupted chunks have End Stone replaced with a corrupted variant at a random surface block
- Protected regions (ProtectionAPI) are never corrupted
- Corruption recedes naturally at –1 chunk per day when omen drops below 400

### Effects on Corrupted Chunks

- All mobs in corrupted chunks gain Wither I permanently
- Players in corrupted chunks receive Wither I (1s, refreshed each 10 ticks)
- Particle effects: SCULK_CHARGE and DRAGON_BREATH around corrupted blocks

---

## Dragon Echo

`DragonEchoManager` manages the Dragon Echo event — a periodic re-echo of the Ender Dragon's presence after it has been defeated.

### Trigger

Dragon Echo activates:
- 30 minutes after the Ender Dragon is killed (one-shot `runTaskLater`)
- Repeats if omen remains ≥ 500 at next check

### Effects

- Dragon scream particles spiral outward from the End portal
- All End mobs within 100 blocks gain +15% speed for 2 minutes
- Players hear the dragon roar sound without a dragon entity being present
- Fires a particle beam toward the player who landed the killing blow (if still online)

---

## End Atmospheric Events

`EndAtmosphereManager` (package `atmosphere`) runs a 40-tick task for all players in `THE_END` environment.

### Systems

#### Shattering Echoes
Every 60–120 s: plays `ENTITY_ENDER_DRAGON_HURT` at 0.3 volume at a random offset up to 15 blocks away, spawns 12 `CRIT` particles at the same location. Sends "§8Something shatters in the distance." on 1-in-3 firings.

#### Void Whispers
Every 90–150 s: plays `ENTITY_ENDERMAN_STARE` at 0.1 volume + sends one of six lines:
- "You should not be here."
- "The void has a sound. You are hearing it now."
- "Everything that enters the End becomes part of the End."
- "The silence between heartbeats is not empty."
- "The island is watching. It has always been watching."
- "You are very small, and the void is very patient."

#### Enderman Convergence
Checked every 40 ticks. When 5+ Endermen are within 20 blocks of the player and the 30 s per-player cooldown has expired: plays `ENTITY_ENDERMAN_AMBIENT` at 0.6 volume, spawns 30 `DRAGON_BREATH` particles, sends "§5The Endermen regard you with singular attention."

#### Dragon's Breath as Lament
Active only when the world's dragon battle reports `hasBeenPreviouslyKilled() == true`. Every 80 ticks: 5 `DRAGON_BREATH` particles at Y+20–30 above the player drift slowly downward.

#### Void Tide
World-level event, every 3–5 minutes. Fires to all players in the world: plays `ENTITY_ENDERMAN_AMBIENT` at world spawn, spawns 25 `DRAGON_BREATH` particles around each player, sends "§5A tide passes through the End. Something shifted.", adds +1 omen.

#### Star Map Ceiling
Every 60–90 s: 8 `END_ROD` particles scattered at Y+40–80 within 20 horizontal blocks of the player, simulating stars in the void above.

---

## End Mob Variants

Four End-dimension variants and one overworld variant. All tagged via PDC `vestigium:end_mob_variant`.

| Variant ID | Base Mob | Chance | World | Behaviour |
|---|---|---|---|---|
| `shulker_sentinel` | Shulker | 2% | The End | +100% HP; guaranteed shulker shell drop |
| `void_touched_enderman` | Enderman | ~1% | The End | Glowing; on death spawns 2 Vex, drops 3 ender pearls, +5 omen |
| `chorus_phantom_end` | Enderman | ~0.3% | The End | Applies Levitation I on hit; drops 2 chorus fruit |
| `corrupted_endermite` | Endermite | 5% | The End | Glowing; applies Blindness (2s) on hit; drops nether quartz |
| `wailing_phantom` | Phantom | 3% | Any world | On death: phantom scream sound + Slowness II + Weakness I to all players within 10 blocks for 5 seconds |

`chorus_phantom_end` and `void_touched_enderman` both roll on Enderman spawns — chorus phantom takes priority at the lower roll threshold (1 in 300 vs 1 in 100).

`wailing_phantom` is handled in a separate spawn listener without the End environment restriction, since phantoms spawn in the overworld.

---

## End Lore Systems

`EndLoreManager` (`com.vestigium.vestigiumend.lore`) implements four interlocking lore mechanics.

### Bound Dragon Dialogue

While an active Ender Dragon is within **40 blocks** of a player, a random atmospheric actionbar message is displayed from a pool of 10 (10-second cooldown per player). Messages hint at the dragon's residual consciousness and cyclical memory. Checked every 5 ticks.

### Dragon Seal Fragments

One lore fragment per dragon kill. All End players within **150 blocks** of the kill receive a seal. Up to 5 total per player (`vestigium:dragon_seal_count` INTEGER PDC). At 5 seals a completion message fires.

Fragment IDs: `dragon_seal_01` through `dragon_seal_05`. Bundled lore: `dragon_seal.yml`.

Three quest hooks in VestigiumQuests:

| Quest ID | Faction | Type | Requirement |
|---|---|---|---|
| `end_seal_collection` | end_remnants | LORE × 5 | Collect all 5 dragon seal fragments |
| `end_witness_chain` | end_remnants | LORE × 6 | Complete the Witness chain |
| `conclave_convergence` | conclave | LORE × 1 | Witness the Convergence Point |

### The Convergence Point

Standing within **15 blocks of the End world spawn** for **10 seconds** (no X/Z movement) triggers a once-per-player 5-message lore sequence (3-second gaps). Awards `convergence_point_main` fragment. Gate: `vestigium:convergence_witnessed` BYTE.

The final Convergence message also fires the last step of the Witness chain.

### Enderman Witness Chain

Six sequential steps tracked via `vestigium:witness_step` INTEGER PDC. Each step grants `enderman_witness_01` through `enderman_witness_06`. Completion sets `vestigium:witness_complete` BYTE.

| Step | Trigger |
|---|---|
| 1 | Enter the End for the first time |
| 2 | Kill 1 Enderman in the End |
| 3 | Kill 10 Endermen in the End (`vestigium:enderman_end_kills`) |
| 4 | Stand still 30s in the End while a nearby Enderman isn't targeting you |
| 5 | 5+ Endermen within 10 blocks simultaneously |
| 6 | Witness The Convergence Point |

Bundled lore files: `enderman_witness.yml`, `end_convergence.yml`.
