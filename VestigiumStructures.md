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

Schematics are placed in `plugins/VestigiumStructures/schematics/`. The loader supports three formats via `ClipboardFormats.findByFile()` (format is auto-detected):

| Extension | Format | Source |
|---|---|---|
| `.schem` | Sponge v2/v3 NBT | WorldEdit 7+ `//schematic save` |
| `.schematic` | Legacy MCEdit / WE6 NBT | Older schematics |
| `.nbt` | Vanilla structure | Minecraft `/place template` |

WorldEdit or FAWE must be installed as a soft dependency for schematic loading to activate. If neither is present, the registry still loads all YAML definitions normally — only physical placement is unavailable.

**Note:** 35 of the 40 Cartographer Chain structures still need schematics built in-world.

---

## Structure Anchors (BlockStructureTag)

When a structure is placed, its world position is recorded in the **chunk's PDC** as a comma-delimited list of `x:y:z=structureId` entries under the key `vestigium:structure_anchors`. This allows O(1) lookup of which structure (if any) occupies a given block position without world scanning.

```java
String structureId = BlockStructureTag.get(chunk, x, y, z); // null if none
BlockStructureTag.set(chunk, x, y, z, "ancient_guardian_chamber");
BlockStructureTag.remove(chunk, x, y, z);
```

---

## Schematic Loading

`SchematicManager` handles format-agnostic loading from `plugins/VestigiumStructures/schematics/`. It is only initialised when WorldEdit or FAWE is detected at startup.

```java
SchematicManager sm = plugin.getSchematicManager();
if (sm != null) {
    Optional<Clipboard> clip = sm.load("ancient_guardian_chamber");
    clip.ifPresent(c -> plugin.getStructurePlacer().paste(c, targetLocation));
}
```

`SchematicManager.load(structureId)` tries each supported extension in order (`.schem`, `.schematic`, `.nbt`) and uses `ClipboardFormats.findByFile()` for format detection. Loaded clipboards are not cached — each call reads from disk.

`StructurePlacer.paste(Clipboard, Location)` opens a WorldEdit `EditSession`, builds a paste operation with `ClipboardHolder`, and calls `Operations.complete()`. The origin of the schematic (the clipboard's origin vector) is translated to match the target location. Paste runs synchronously on the server thread.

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

Wandering dungeons migrate through the world via two mechanisms.

### Daily Drift

A BukkitRunnable checks every 30 minutes whether any wandering structure is due a daily move (24 real-world hours since `last_daily_migrate`). When triggered:

1. Players within 50 blocks of the anchor receive a **30-second warning** (chat message + actionbar).
2. After 30 seconds, any players still inside are **teleported** to the new anchor position + 2 blocks offset.
3. The anchor moves **16 blocks (1 chunk)** along a stored `heading` angle.
4. The heading drifts **±45 degrees** each day for organic, wandering movement.
5. `last_daily_migrate` and `heading` are saved to `wandering.yml`.

**Terrain collision** — if the new surface Y differs from the current anchor Y by more than 30 blocks, or if the destination is WorldGuard-protected, that day's drift is skipped. The timestamp still advances to prevent storm retries.

### Seasonal Jump

`SeasonChangeEvent` via the EventBus triggers a large **200–800 block jump** in a random direction. Players at the old anchor are teleported immediately; no warning period. A server-wide message announces the new approximate location.

### Persistence

`plugins/VestigiumStructures/wandering.yml` stores per-entry: `world`, `x`, `y`, `z`, `heading`, `last_daily_migrate` (Unix ms). `save()` is called on server shutdown. `shutdown()` cancels the check task cleanly.
