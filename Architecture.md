# Architecture

## Module Dependency Graph

```
                        ┌─────────────────┐
                        │  VestigiumLib   │  (load: STARTUP)
                        │  shared APIs    │
                        └────────┬────────┘
                                 │ depends on
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
   ┌──────▼──────┐       ┌───────▼──────┐      ┌───────▼──────┐
   │VestigiumLib │       │VestigiumLib  │      │VestigiumLib  │
   │(all 15 sub- │  ...  │              │      │              │
   │  modules)   │       │              │      │              │
   └─────────────┘       └──────────────┘      └──────────────┘
```

All 16 non-lib modules declare `depend: [VestigiumLib]` and `load: POSTWORLD`. No module imports another module's classes — all cross-module communication goes through the EventBus or VestigiumLib APIs.

### Full Dependency Matrix

| Module | Depends On |
|---|---|
| VestigiumLib | — (none) |
| VestigiumPlayer | VestigiumLib |
| VestigiumMobs | VestigiumLib |
| VestigiumMagic | VestigiumLib |
| VestigiumNPC | VestigiumLib |
| VestigiumStructures | VestigiumLib |
| VestigiumWorld | VestigiumLib |
| VestigiumQuests | VestigiumLib |
| VestigiumLore | VestigiumLib |
| VestigiumEconomy | VestigiumLib |
| VestigiumCombat | VestigiumLib |
| VestigiumAtmosphere | VestigiumLib |
| VestigiumCaves | VestigiumLib |
| VestigiumNether | VestigiumLib |
| VestigiumOcean | VestigiumLib |
| VestigiumEnd | VestigiumLib |

### Soft Dependencies

VestigiumLib soft-depends on:
- **WorldGuard** — ProtectionAPI checks region flags
- **GriefPrevention** — ProtectionAPI checks claim ownership
- **LuckPerms** — LuckPermsHook for group/permission queries
- **PlaceholderAPI** — PlaceholderAPIHook registers `%vestigium_*%` placeholders

Both are lazy-initialised on first use. All 16 sub-modules inherit protection checks via `VestigiumLib.getProtectionAPI()` at no extra config.

---

## Load Order

```
STARTUP  → VestigiumLib
POSTWORLD → all 16 sub-modules (order within POSTWORLD is not guaranteed)
```

VestigiumLib calls `Keys.init(plugin)` in `onEnable()`, making all NamespacedKeys available before any sub-module loads.

---

## Inter-Plugin Communication — EventBus

Sub-modules never call each other's APIs directly. Instead, they fire and subscribe to events through `VestigiumLib.getEventBus()`.

```java
// Fire an event (any module)
VestigiumLib.getEventBus().fire(new OmenThresholdEvent(score, ascending));

// Subscribe (any module, typically in init())
VestigiumLib.getEventBus().subscribe(OmenThresholdEvent.class, event -> { ... });
```

The EventBus is synchronous, isolated-exception (one bad listener doesn't kill others), and cleared on VestigiumLib disable.

### Published Events

| Event | Fired By | Consumed By |
|---|---|---|
| `OmenThresholdEvent` | OmenAPI | CataclysmManager, QuestTracker |
| `SeasonChangeEvent` | SeasonAPI | WanderingDungeonManager, TravelingNPCManager, QuestTracker |
| `TidalChangeEvent` | SeasonAPI | TidalEventManager (VestigiumOcean) |
| `CataclysmStartEvent` | CataclysmManager | PlayerStatTracker |
| `CataclysmEndEvent` | CataclysmManager | EcologicalMemoryManager, PlayerStatTracker |
| `LoreFragmentGrantedEvent` | LoreDeliveryManager | QuestTracker, PlayerStatTracker |
| `PlayerReputationChangeEvent` | (economy/quest reward) | VillageExpansionManager |
| `WorldBossSpawnEvent` | StructureNPCSpawner | NamedWardenManager |
| `VillageExpansionEvent` | VillageExpansionManager | (listeners) |

---

## Shared API Surface (VestigiumLib)

```java
VestigiumLib.getOmenAPI()        // OmenAPI  — read/modify omen score
VestigiumLib.getSeasonAPI()      // SeasonAPI — current season, tidal phase
VestigiumLib.getLoreRegistry()   // LoreRegistry — lore content, fragment tracking
VestigiumLib.getProtectionAPI()  // ProtectionAPI — WorldGuard/GP check
VestigiumLib.getParticleManager()// ParticleManager — TPS-gated particle queue
VestigiumLib.getEventBus()       // EventBus — cross-module pub/sub
```

---

## Permissions

Two umbrella nodes defined in **VestigiumLib's `plugin.yml`** cover the entire suite:

| Node | Default | Description |
|---|---|---|
| `vestigium.admin` | op | Inherits every admin-level permission across all 16 modules |
| `vestigium.use` | true | Inherits all player-facing permissions |

Grant `vestigium.admin` to staff. `vestigium.use` is `default: true` so it applies to everyone automatically. LuckPerms treats these as standard permission nodes — individual children can be overridden per-player as needed.

**All commands declare a `permission:` field** in their module's `plugin.yml`, making them fully manageable via LuckPerms without needing to grant the umbrella node.

---

## PDC Key Registry

All NamespacedKeys live in `com.vestigium.lib.util.Keys`. Sub-modules reference `Keys.SOME_KEY` rather than constructing their own keys, preventing collisions.

Keys are initialised once via `Keys.init(plugin)` in VestigiumLib.onEnable(). See [VestigiumLib](VestigiumLib#pdc-key-registry) for the full key list.
