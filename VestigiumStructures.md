# VestigiumStructures

Structure registry, wandering dungeon migration, NPC and boss spawning inside structures.

---

## Structure Registry

Structures are defined in YAML files at `plugins/VestigiumStructures/structures/*.yml`. The registry loads all files on enable and seeds 5 defaults on first run.

### Built-in Structures

| ID | Name | Notes |
|---|---|---|
| `cartographer_waystone_1` | Cartographer's First Waystone | Step 0 of the Final Cartographer Chain |
| `cartographer_terminus` | Cartographer's Terminus | Step 39 of the Final Cartographer Chain |
| `ancient_guardian_chamber` | Ancient Guardian Chamber | Named Warden boss arena |
| `antecedent_vault` | Antecedent Vault | Requires Antecedent Cipher fragment to access lore |
| `deep_archive_alpha` | Deep Archive Alpha | Faction history, founding records |

### Structure YAML Format

```yaml
id: my_structure
name: My Structure
schematicFile: my_structure.schem   # in plugins/VestigiumStructures/schematics/
biomes:
  - PLAINS
  - FOREST
spawnNPCs: true
spawnBoss: false
loreKey: my_structure               # matches a lore/*.yml filename
minY: 40
maxY: 80
```

Schematics are WorldEdit `.schem` files placed in `plugins/VestigiumStructures/schematics/`. **Note:** 35 of the 40 Cartographer Chain structures still need schematics built in-world.

---

## Structure Anchors (BlockStructureTag)

When a structure is placed, its world position is recorded in the **chunk's PDC** as a comma-delimited list of `x:y:z=structureId` entries under the key `vestigium:structure_anchors`. This allows O(1) lookup of which structure (if any) occupies a given block position without world scanning.

```java
String structureId = BlockStructureTag.get(chunk, x, y, z); // null if none
BlockStructureTag.set(chunk, x, y, z, "ancient_guardian_chamber");
BlockStructureTag.remove(chunk, x, y, z);
```

---

## NPC and Boss Spawning

`StructureNPCSpawner` listens to `PlayerMoveEvent` and checks the entering chunk's `structure_anchors` PDC. When a player enters a structure for the first time:

1. Spawns thematic Villager NPCs at positions defined in the structure YAML.
2. If `spawnBoss: true`, fires `WorldBossSpawnEvent` via the EventBus — `NamedWardenManager` (VestigiumMobs) handles the actual Warden spawn.
3. If the structure has a `loreKey`, triggers `LoreDeliveryManager` (VestigiumLore) to deliver the fragment.
4. Fires `spawnPaleWanderer(location)` on `SpecialNPCManager` (VestigiumNPC) if the structure is undiscovered.

All of the above is done through EventBus events — no direct cross-module method calls.

---

## Wandering Dungeons

Wandering dungeons are transient structures that migrate to a new location each season.

- Migration is triggered by `SeasonChangeEvent` (EventBus subscription in WanderingDungeonManager)
- Current dungeon positions are persisted to `plugins/VestigiumStructures/wandering.yml`
- `save()` is called from `VestigiumStructures.onDisable()`
- Migration runs on the main thread (one-shot `runTask()`, not a repeating timer)
