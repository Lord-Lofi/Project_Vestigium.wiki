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

`ParrySystem` — raising a shield within **350 ms** of an incoming hit counts as a successful parry.

### Mechanics

| Property | Value |
|---|---|
| Parry window | 350 ms from shield right-click to incoming hit |
| Cooldown | 2 000 ms between successful parries |
| Damage on success | 0 (fully negated, event cancelled) |
| Attacker stagger | Slowness I for 3 s + knockback away from defender |

On success the defender sees `§a⚔ PARRY!` on the actionbar and hears a shield-block sound. The attacker sees `§c⚔ Parried!`.

Shield raise is detected via `PlayerInteractEvent` RIGHT_CLICK while holding a shield in either hand. Any right-click resets the parry window.

---

## Boss Fight Mechanics

`BossFightManager` manages phase transitions for Named Wardens and structure bosses. Boss entities are identified by PDC key `vestigium:named_warden` (STRING). Current phase stored in `vestigium:boss_phase` (INTEGER 0–3).

### Phase Transitions

| Phase | HP Threshold | Speed Buff | Visual / Audio | Extra |
|---|---|---|---|---|
| 1 | ≤ 75% | SPEED 0 (+10%) | CRIT particle ring, `WARDEN_AMBIENT` | Broadcasts `§e[Name] begins to shift.` (50-block radius) |
| 2 | ≤ 50% | SPEED 1 (+20%) | EXPLOSION_EMITTER ring, `WARDEN_SONIC_BOOM` | Broadcasts `§6[Name] enters a second phase!` |
| 3 | ≤ 25% | SPEED 2 (+30%) | Lava ring (r=4), dual sounds | Broadcasts `§4[Name] unleashes its full power!` (80-block radius); outgoing damage ×1.25 |

Phases are one-way — the phase counter only increases. The damage bonus is applied via a separate `EntityDamageByEntityEvent` listener.

- Boss kill fires `EntityDeathEvent` which `PlayerStatTracker` catches to increment `vp_boss_kills`

---

## Commands

| Command | Permission | Description |
|---|---|---|
| `/vcombat` | `vestigium.combat.use` | Show your current combo count and combat state |
