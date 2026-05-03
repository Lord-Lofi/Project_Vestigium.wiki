# VestigiumCombat

Melee combo multipliers, parry mechanics, and boss fight enhancements.

---

## Combo System

`ComboSystem` tracks consecutive melee hits per player. The combo counter resets if the player misses (no hit within the combo window) or takes damage.

### Combo Tiers

| Hits | Tier | Damage Multiplier | Effects |
|---|---|---|---|
| 1–2 | — | 1.0× | None |
| 3–5 | T3 | 1.2× | CRIT particle at hit location |
| 6–9 | T6 | 1.4× | SWEEP_ATTACK particle + knockback |
| 10+ | FURY | 1.75× | EXPLOSION particle + AOE 1.5 damage to all entities within 2.5 blocks + **combo resets** |

The FURY tier (10+ hits) is intentionally self-resetting — landing the 10th hit triggers the AOE burst and starts the combo back at 0.

---

## Parry

A successful parry (timed block with a shield or sword at the moment of an attack) negates incoming damage and briefly staggers the attacker. Implementation is in `ParrySystem`.

---

## Boss Fight Mechanics

Boss entities (Named Wardens, structure bosses) have enhanced fight phases managed by the combat module:

- **Phase transitions** at 75%, 50%, and 25% HP
- Phase transitions trigger particle bursts, sound cues, and stat changes (speed/damage boost)
- Boss kill fires `EntityDeathEvent` which `PlayerStatTracker` catches to increment `vp_boss_kills`

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vcombat stats` | `vestigium.combat` | Show your current combo and kill stats |
