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

## Nether Mob Manager

`NetherMobManager` applies Nether biome-specific spawn modifiers:

| Biome | Effect |
|---|---|
| Soul Sand Valley | Soul-Touched Skeleton variant: leaves soul flame on death |
| Crimson Forest | Hoglin +15% damage when in pack of 3+ |
| Basalt Deltas | Magma Cube splits into 4 instead of 3 |
| Warped Forest | Endermen have +20% speed in Warped Forest only |
