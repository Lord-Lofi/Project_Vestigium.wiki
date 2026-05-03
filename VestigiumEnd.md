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
- Corruption recedes naturally at a rate of –1 chunk per day when omen drops below 400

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

## End Mob Manager

`EndMobManager` applies End biome spawn modifiers:

| Mob | Variant | Chance | Change |
|---|---|---|---|
| Enderman | Void Walker | 0.5% | +30% speed, teleports last attacker on hit (shared with overworld variant in [VestigiumMobs](VestigiumMobs)) |
| Endermite | Corrupted | 5% (in corrupted chunks) | Applies Blindness 2s on bite |
| Shulker | Elder Shulker | 2% | Fires 3 projectiles per shot instead of 1 |
| Phantom | Wailing Phantom | 3% | Scream on death that applies Fear (Slowness II + Weakness I, 5s) in 10-block radius |
