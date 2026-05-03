# VestigiumAtmosphere

Ambient audio, particle effects, and weather overlays that respond to omen level, season, time of day, and biome.

---

## Ambient Sound System

Ambient sounds play to individual players based on their surroundings and the current server state. All sounds are played client-side via `Player.playSound()` — no world sounds that other players would hear.

### Triggers

| Condition | Sound |
|---|---|
| Night + omen ≥ 400 | Low rumble, distant warden heartbeat |
| Cave biome | Dripping water, distant echo |
| Ocean biome + tidal phase HIGH | Wave crash, wind |
| Winter season | Wind howl, creaking ice |
| Cataclysm active | Event-specific ambient loop |

### TPS Gating

All atmospheric particles go through `ParticleManager` with `ParticlePriority.ATMOSPHERIC`, meaning they are the first priority level skipped when TPS drops below 18. Ambient audio is not TPS-gated (it costs nothing server-side).

---

## Particle Effects

Atmospheric particles are placed on the world around online players to reinforce the current state:

| State | Particle |
|---|---|
| Omen ≥ 600 | SCULK_CHARGE drifting upward at night |
| Cataclysm active | Effect-specific particles near epicenter |
| Winter | Occasional snowflake particles in exposed areas |
| Near structure | Subtle END_ROD glow |

---

## Weather Overlay

VestigiumAtmosphere can trigger custom weather sequences (beyond vanilla rain/thunder) that align with cataclysm events:

- **Blood Rain** — red-tinted particle rain during Blood Moon cataclysm
- **Ash Fall** — grey particle fallout after Volcanic Eruption
- **Void Static** — flickering particle static during Planar Rift

These are visual only and do not affect block physics.
