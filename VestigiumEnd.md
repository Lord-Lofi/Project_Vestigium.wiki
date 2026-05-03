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
