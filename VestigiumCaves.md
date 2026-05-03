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
- Cave spiders in deep caves have a chance to apply Poison II instead of Poison I
- Silverfish in ancient structures are always hostile (no dormant state)
- Skeleton variants in deep slate caves have a 5% chance of the Sculk-Infested variant (see [VestigiumMobs](VestigiumMobs))

---

## Cave Events

`CaveEventManager` triggers underground-specific events:

| Event | Trigger | Effect |
|---|---|---|
| Tremor | Tectonic pressure approaching 1000 | Ground shake particles, ambient rumble |
| Crystal Resonance | Player near amethyst geode at high omen | Particle burst, omen +5 |
| Deep Pulse | Random, low-light cave areas | Sculk particles spread briefly, mobs alerted |

Events are checked on a repeating task stored as a named field and cancelled on shutdown.
