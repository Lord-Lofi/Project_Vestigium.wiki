# VestigiumMagic

Spell casting, mana management, and artifact items with unique right-click abilities.

---

## Mana

Mana is stored as an INTEGER on each Player's PDC under `vestigium:vm_mana`.

- **Maximum**: 100
- **Regen**: +5 every 10 seconds (200 ticks), for all online players
- Capped between 0 and 100 at all times

```
/vmana    — display your current mana
```

---

## Spells

Spells are defined in YAML files at `plugins/VestigiumMagic/spells/*.yml`. The SpellRegistry loads all files on enable and seeds 6 built-in defaults on first run.

### Built-in Spells

| ID | Name | Effect Type | Material Trigger | Mana | Cooldown | Omen Req |
|---|---|---|---|---|---|---|
| `bolt` | Sculk Bolt | BOLT | ECHO_SHARD | 20 | 3s | 0 |
| `burst` | Soul Burst | BURST | SOUL_SAND | 35 | 8s | 200 |
| `ward` | Pale Ward | WARD | AMETHYST_SHARD | 25 | 15s | 0 |
| `pull` | Void Pull | PULL | ENDER_EYE | 15 | 5s | 100 |
| `blink` | Rift Blink | BLINK | ENDER_PEARL | 30 | 6s | 0 |
| `reveal` | Deep Reveal | REVEAL | SPYGLASS | 10 | 20s | 150 |

### Casting

Right-clicking air or a block while holding a spell's trigger material fires the spell, provided:
1. Effective omen ≥ `omenRequired`
2. Spell is not on cooldown
3. Player has enough mana

On success, mana is deducted and the cooldown is set. Cooldowns are in-memory (UUID → Map<spellId, expireMillis>) and do not persist across restarts.

### Effect Types

| Type | Behaviour |
|---|---|
| `BOLT` | Fires a SCULK_SOUL particle beam in the player's look direction; damages the first LivingEntity hit |
| `BURST` | Damages all LivingEntities within range, EXPLOSION particles |
| `WARD` | Gives the caster Resistance + Glowing for `power × 100` ticks |
| `PULL` | Pulls the nearest LivingEntity within range toward the caster |
| `BLINK` | Teleports the caster forward along their look direction until hitting a solid block |
| `REVEAL` | Makes all LivingEntities within range glow for 10 seconds (200 ticks) |

### Adding Custom Spells

Create a YAML file in `plugins/VestigiumMagic/spells/`:

```yaml
id: my_spell
name: My Spell
effectType: BOLT
castItemMaterial: BLAZE_ROD
manaCost: 25
cooldownMs: 5000
omenRequired: 300
range: 12.0
power: 2.0
```

Reload the server (or re-run `spellRegistry.load()`) to pick up the new file.

---

## Artifacts

Artifact items have the PDC tag `vestigium:artifact_type` set to their artifact ID. Right-clicking an artifact triggers a unique ability managed by `ArtifactManager`.

Artifacts are created by VestigiumMagic — items dropped by other modules (e.g. DoppelgangerManager's Soul Mirror) are thematic copies and do **not** carry the PDC tag, so they do not trigger artifact abilities.

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vmana` | `vestigium.mana` | Show your current mana |
