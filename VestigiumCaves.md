# VestigiumCaves

Cave-specific atmosphere, mob variants, and underground events.

---

## Cave Atmosphere

`CaveAtmosphereManager` detects when players are underground (below sea level with a solid ceiling) and applies:
- Reduced ambient light particles
- Cave-specific ambient sound triggers (see [VestigiumAtmosphere](VestigiumAtmosphere))
- Slow particle fog effect in deep caves (y < 0)

Atmosphere tasks are stored as a named `BukkitRunnable` field and cancelled on shutdown.

---

## Cave Mob Manager

`CaveMobManager` applies modifiers to mobs that spawn underground:

- Increased base HP for mobs spawning below y=0
Three rare variants of naturally-spawning cave mobs. All tagged via PDC `vestigium:cave_mob_variant`.

| Variant ID | Base Mob | Chance | Spawn Condition | Behaviour |
|---|---|---|---|---|
| `crystalback_spider` | Cave Spider | 3% | Any underground | Applies Poison II (3s) on hit; drops 2 amethyst shards |
| `deep_sentinel` | Zombie | 1% | Below Y=0 | +50% HP; drops 3 iron nuggets |
| `echo_shrieker` | Skeleton | 0.5% | Below Y=−40 | Glowing; on death plays Warden death sound and adds +3 omen |

---

## Cave Events

`CaveEventManager` triggers underground-specific events:

| Event | Trigger | Effect |
|---|---|---|
| Tremor | Tectonic pressure approaching 1000 | Ground shake particles, ambient rumble |
| Crystal Resonance | Player near amethyst geode at high omen | Particle burst, omen +5 |
| Deep Pulse | Random, low-light cave areas | Sculk particles spread briefly, mobs alerted |

Events are checked on a repeating task stored as a named field and cancelled on shutdown.
