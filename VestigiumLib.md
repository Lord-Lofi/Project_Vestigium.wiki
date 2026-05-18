# VestigiumLib

The shared foundation for all Vestigium modules. Loads at `STARTUP` so its APIs are available before any sub-module initialises. Every other module declares `depend: [VestigiumLib]`.

---

## APIs

### OmenAPI

The **omen score** (0–1000) is a global measure of supernatural pressure on the server. It rises from player actions (kills, lore discovery, boss kills) and decays passively at –1/hour when nothing is happening. At night the effective score is multiplied by **1.25×**.

```java
OmenAPI api = VestigiumLib.getOmenAPI();

double raw       = api.getOmenScore();          // raw 0-1000
double effective = api.getEffectiveOmenScore(); // night-multiplied
api.addOmen(50);
api.setOmen(0);
```

**Threshold events** are fired via the EventBus whenever the score crosses a tier boundary in either direction:

| Score | Tier |
|---|---|
| 0–199 | Calm |
| 200–399 | Unsettled |
| 400–599 | Ominous |
| 600–799 | Dire |
| 800–999 | Catastrophic |
| 1000 | Herobrine |

Event: `OmenThresholdEvent(double score, boolean ascending)`

---

### SeasonAPI

Real-time seasons, each lasting 30 real days. The tidal clock runs a 12-hour cycle with 12 phases.

```java
SeasonAPI api = VestigiumLib.getSeasonAPI();

Season season  = api.getCurrentSeason();   // SPRING, SUMMER, AUTUMN, WINTER
TidalPhase tp  = api.getCurrentTidalPhase();
```

**Events fired via EventBus:**
- `SeasonChangeEvent(Season previous, Season current)`
- `TidalChangeEvent(TidalPhase previous, TidalPhase current)`

Seasons affect: mob spawns (PassiveMobManager), quest availability, wandering dungeon migration, NPC travel schedules, market prices.

---

### LoreRegistry

Manages lore text files and per-player fragment tracking.

```java
LoreRegistry reg = VestigiumLib.getLoreRegistry();

String text    = reg.getLoreText("cartographer_waystone_1");
boolean hasIt  = reg.hasFragment(player, "cartographer_waystone_1");
reg.grantFragment(player, "cartographer_waystone_1");  // fires LoreFragmentGrantedEvent
```

**Bundled lore files** (auto-extracted to `plugins/VestigiumLib/lore/` on first run):

| File | Content |
|---|---|
| `cartographer_waystone_1.yml` | First waystone inscription — the trail begins |
| `cartographer_terminus.yml` | Final waystone — forty stones, the Cartographer's last words |
| `deep_archive_alpha.yml` | Founding Record — faction history and origin |
| `ancient_guardian_chamber.yml` | Named Warden lore, Conclave deep survey |
| `antecedent_vault.yml` | "The Antecedent was not a person. It was a condition." |
| `dragon_seal.yml` | Dragon Seal fragments 01–05 (End lore) |
| `enderman_witness.yml` | Enderman Witness Chain steps 01–06 |
| `end_convergence.yml` | The Convergence Point sequence |
| `end_biomes.yml` | Atmospheric lore for all 7 End biome zones |
| `end_structures.yml` | Lore for all 8 End structure types |
| `piglin_expedition_log.yml` | Piglin expedition log (Nether faction quest reward) |
| `piglin_golden_directive.yml` | Piglin golden directive (Nether faction quest reward) |
| `drowned_civilization.yml` | Drowned Civilization archive texts (Tier 1–4) |
| `soul_road.yml` | Soul Road milestone and arrival fragments |

Fragment IDs are stored as comma-delimited strings on the Player's PDC under `vestigium:vl_fragments`.

---

### ProtectionAPI

Lazy-initialised wrapper for WorldGuard and GriefPrevention. Safe to call even if neither plugin is installed.

```java
boolean safe = VestigiumLib.getProtectionAPI().isProtected(location);
```

Also tags player-placed blocks on `BlockPlaceEvent` (`vestigium:player_placed = 1`) so cataclysm and world-alteration code can skip them.

---

### ParticleManager (TPS-gated)

All particle effects should go through the manager rather than `World.spawnParticle()` directly. The manager checks TPS and skips or reduces effects at low performance:

| TPS | Behaviour |
|---|---|
| ≥18 | Full effects |
| 15–17 | 50% of particles |
| 12–14 | 25% of particles |
| <12 | All particles suspended |

```java
VestigiumLib.getParticleManager()
    .queueParticle(location, Particle.SCULK_SOUL, null, ParticlePriority.GAMEPLAY);
```

Priorities: `ATMOSPHERIC` (skipped first), `GAMEPLAY` (kept longer), `CRITICAL` (never skipped).

---

### EventBus

```java
EventBus bus = VestigiumLib.getEventBus();

bus.fire(new MyEvent(...));
bus.subscribe(MyEvent.class, e -> handleIt(e));
```

Synchronous dispatch. Per-listener exception isolation. `clear()` called on VestigiumLib disable. See [Architecture](Architecture#inter-plugin-communication--eventbus) for the full event table.

---

### LuckPermsHook

```java
LuckPermsHook lp = VestigiumLib.getLuckPermsHook();  // may be null if LP absent
if (lp != null && lp.isAvailable()) {
    String group = lp.getPrimaryGroup(player);
    lp.grantPermission(player, "vestigium.some.node"); // async
}
```

---

### PlaceholderAPIHook

Built-in `%vestigium_*%` placeholders registered automatically:

| Placeholder | Value |
|---|---|
| `%vestigium_omen%` | Raw omen score |
| `%vestigium_omen_effective%` | Night-adjusted score |
| `%vestigium_omen_tier%` | Tier name (Calm … Herobrine) |
| `%vestigium_season%` | Current season name |
| `%vestigium_rep_<faction>%` | Player's reputation with named faction |

Sub-modules can add their own placeholders:
```java
PlaceholderAPIHook.register("mana", player -> String.valueOf(SpellCaster.getMana(player)));
```

---

## PDC Key Registry

All keys live in `com.vestigium.lib.util.Keys`. Initialised once in `VestigiumLib.onEnable()`.

| Key | Type | Used By |
|---|---|---|
| `vestigium:omen_score` | DOUBLE | OmenAPI |
| `vestigium:season` | STRING | SeasonAPI |
| `vestigium:vl_fragments` | STRING | LoreRegistry |
| `vestigium:player_placed` | INTEGER | ProtectionAPI |
| `vestigium:rep_<faction>` | INTEGER | Economy/Quests |
| `vestigium:warden_kills` | INTEGER | PlayerStatTracker |
| `vestigium:lore_fragment` | STRING | LoreDeliveryManager |
| `vestigium:jungle_marker` | INTEGER | StructureNPCSpawner |
| `vestigium:chunk_explored` | INTEGER | PlayerStatTracker |
| `vestigium:structure_anchors` | STRING | BlockStructureTag |
| `vestigium:pack_role` | STRING | PassiveMobManager |
| `vestigium:seasonal_buff` | STRING | PassiveMobManager |
| `vestigium:vm_mana` | INTEGER | SpellCaster |
| `vestigium:special_npc_type` | STRING | SpecialNPCManager |
| `vestigium:ferryman_target` | STRING | SpecialNPCManager |
| `vestigium:ve_looted` | INTEGER | TreasureManager |
| `vestigium:loot_table` | STRING | TreasureManager |

---

## Soft Dependencies

Declared in `plugin.yml` as `softdepend: [WorldGuard, GriefPrevention, LuckPerms, PlaceholderAPI]`. All are optional — absence is handled gracefully.
