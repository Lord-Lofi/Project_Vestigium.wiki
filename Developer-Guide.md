# Developer Guide

---

## Branching Strategy

- All development work happens on **feature branches** off `develop`
- Branch naming: `feature/<short-description>`, e.g. `feature/cave-mob-variants`
- Never commit directly to `main` or `develop`
- PRs merge feature → develop; releases merge develop → main

```powershell
git checkout develop
git checkout -b feature/my-feature
# ... do work ...
git push origin feature/my-feature
# open PR to develop
```

---

## Commit Style

- Use conventional commit prefixes: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`
- Subject line ≤ 72 characters
- Body: explain _why_, not what (the diff shows what)
- No `Co-Authored-By` trailers

Example:
```
fix: cancel seasonal task in PassiveMobManager shutdown

BukkitRunnable was leaking on reload because shutdown() wasn't wired
to onDisable().
```

---

## Adding a New Module

1. Create a new Maven module under the repo root with `mvn archetype:generate` or copy an existing module's `pom.xml`.
2. Add `VestigiumLib` as a `provided` dependency.
3. Declare in `plugin.yml`:
   ```yaml
   depend: [VestigiumLib]
   load: POSTWORLD
   ```
4. Add the new module to the root `pom.xml` `<modules>` list.
5. Follow the BukkitRunnable lifecycle pattern (see below).

---

## BukkitRunnable Lifecycle Pattern

Every repeating task must follow this pattern — this was the subject of a full-suite audit and is enforced on all 32 task usages across 16 modules.

```java
public class MyManager {
    private BukkitRunnable myTask;          // 1. store as field

    public void init() {
        myTask = new BukkitRunnable() {
            @Override public void run() { /* ... */ }
        };
        myTask.runTaskTimer(plugin, 0L, 200L); // 2. start in init()
    }

    public void shutdown() {
        if (myTask != null) myTask.cancel(); // 3. cancel in shutdown()
    }
}
```

Wire `shutdown()` from the plugin's `onDisable()`:

```java
@Override
public void onDisable() {
    if (myManager != null) myManager.shutdown();
}
```

Failing to cancel tasks causes them to run indefinitely after `/reload` and creates task ID leaks that are hard to diagnose.

---

## Cross-Module Communication

Modules must **not** import each other's classes. All cross-module communication goes through:

1. **EventBus** — for event notifications (see [Architecture](Architecture#inter-plugin-communication--eventbus))
2. **VestigiumLib APIs** — for shared state (OmenAPI, SeasonAPI, etc.)
3. **PDC** — for entity/block/player state that persists across sessions

If you find yourself writing `import com.vestigium.vestigiummagic.*` in VestigiumNPC, stop — use the EventBus instead.

---

## Adding a New Spell

1. Create `plugins/VestigiumMagic/spells/my_spell.yml` (see [VestigiumMagic](VestigiumMagic#adding-custom-spells) for format).
2. Add the effect type to `SpellDefinition.EffectType` enum if it's a new type.
3. Add a `case MY_TYPE -> castMyType(player, spell);` in `SpellCaster.executeSpell()`.
4. Implement `castMyType()` following the existing pattern (use `ParticleManager`, play a sound, call `player.damage()` or potion effects).

---

## Adding a New Quest

1. Create `plugins/VestigiumQuests/quests/my_quest.yml` (see [VestigiumQuests](VestigiumQuests#quest-yaml-format) for format).
2. If it's a new quest type, add the type to `QuestDefinition.QuestType` enum and add a handler branch in `QuestTracker`.
3. If it's part of a new chain, set `chainId` and `chainStage` on each step. QuestTracker enforces stage ordering automatically.

---

## Adding a New Structure

1. Build the structure in-world using WorldEdit.
2. Export: `//schematic save my_structure`
3. Copy the `.schem` file to `plugins/VestigiumStructures/schematics/`.
4. Create `plugins/VestigiumStructures/structures/my_structure.yml` (see [VestigiumStructures](VestigiumStructures#structure-yaml-format)).
5. If the structure has lore, create the lore YAML at `plugins/VestigiumLib/lore/my_structure.yml`.

---

## Testing

- Use a local Paper 1.21.11 server with all 16 jars deployed
- Test BukkitRunnable tasks by doing `/reload` — tasks should not leak
- Test EventBus events with `/omen set <value>` and `/season set <season>` admin commands
- The TPS monitor affects particle output — test at simulated low TPS by spawning many entities
