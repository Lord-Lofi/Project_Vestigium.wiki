# VestigiumWorld

Cataclysm events, living world mechanics (roads and invasive spread), ecological memory (biome health and tectonic pressure), and village expansion.

---

## Cataclysm System

`CataclysmManager` manages server-wide catastrophic events that reshape the world and affect all players. Events are triggered manually, by omen threshold crossings, or by tectonic pressure.

### Escalation Chains

Cataclysms can escalate from one event into a more severe follow-up:

| Chain | Sequence |
|---|---|
| Celestial | Meteor → Celestial Convergence → Volcanic Eruption → Corruption Storm or Astral Surge → Herobrine |
| Geological | Sinkhole → Planar Rift → Fracture → Void Bloom |
| Forest | Canopy Fire → Withering |

Escalation is handled by the `escalationTask` (stored field, cancelled on shutdown).

### Omen-Triggered Auto-Starts

`omenTriggerTask` runs periodically and may start a cataclysm automatically when the omen score crosses a threshold:

| Omen | Auto-Start |
|---|---|
| 200+ | Small events (mobs, weather) |
| 400+ | Earthquake, Blood Moon |
| 600+ | Planar Rift |
| 800+ | Astral Convergence |
| 1000 | Herobrine |

### Recovery — The Long Exhale

30 seconds after any cataclysm ends, `runTaskLater` fires "The Long Exhale": omen decays, passive mobs respawn, atmosphere calms. This is a one-shot delayed task (not stored, not repeating).

### EventBus Events

- `CataclysmStartEvent` — fired when a cataclysm begins. Contains the cataclysm type and epicenter.
- `CataclysmEndEvent` — fired when it resolves. Contains `isPlayerResolved()` (true if players stopped it, false if it ran its course).

`EcologicalMemoryManager` and `PlayerStatTracker` both subscribe to `CataclysmEndEvent`.

---

## Living World

`LivingWorldManager` makes the world react to player and natural activity.

### Living Roads

Players walking on grass naturally convert it to path blocks over time:
- Each player step on a grass block increments a **walk count** stored in the chunk's PDC
- At **500 steps**, the grass block converts to a path block
- Creates emergent player-made roads without any commands

### Invasive Spread

An async task samples 5 random loaded chunks per server tick and applies a **3% chance** of invasive block spread (e.g. dead bushes spreading, corrupted grass expanding). Block changes always jump back to the main thread via `runTask()`. Protected regions are never modified.

---

## Ecological Memory

`EcologicalMemoryManager` tracks per-chunk biome health (0–100) and tectonic pressure.

### Biome Health

- Starts at 100 for untouched chunks
- Decreases by **–15** on `CataclysmEndEvent`
- Low biome health affects spawn rates and plant growth in that chunk
- Stored in chunk PDC as `vestigium:biome_health`

### Tectonic Pressure

- Increases by **+1 per hour** (async pressure task) per loaded chunk
- At **1000 pressure**, triggers a Sinkhole cataclysm at that chunk's location
- Resets to 0 after triggering
- Stored in chunk PDC as `vestigium:tectonic_pressure`

---

## Village Expansion

`VillageExpansionManager` allows villages to grow organically when faction reputation is high enough.

### Expansion Gates

All of the following must be met:
- Faction health > 80
- Player's `villagers` faction reputation ≥ 300
- At least 7 real days since the last expansion
- Current expansion count < 2 for this villager

When all gates pass, the manager fires `VillageExpansionEvent` via the EventBus (other modules can react) and places new village structures nearby.

### Trigger

`PlayerReputationChangeEvent` (EventBus) triggers the gate check. No repeating task — only runs when reputation actually changes.
