# Building and Deploying

---

## Prerequisites

- Java 21+
- Maven 3.8+
- Paper 1.21.11 API (pulled from PaperMC's Maven repo, declared in root `pom.xml`)

---

## Build Order

VestigiumLib must be installed to the local Maven repository before any sub-module can compile, because they all declare it as a `provided` dependency.

### 1. Build and install VestigiumLib

```powershell
cd VestigiumLib
mvn clean install -q
```

This installs `com.vestigium:VestigiumLib:<version>` into `~/.m2/`.

### 2. Build all sub-modules

From the repo root:

```powershell
mvn clean package -q
```

No output means a clean build. Each module's jar is at `<Module>/target/<Module>-<version>.jar`.

### 3. After every VestigiumLib recompile

Reinstall it to local Maven before rebuilding the sub-modules, or you'll be compiling against a stale jar:

```powershell
cd VestigiumLib && mvn clean install -q && cd ..
mvn clean package -q
```

---

## Release Workflow

After a milestone build, copy all 16 jars to the releases folder:

```powershell
$dest = "C:\Users\sabsb\Desktop\Releases\ProjectVestigium-1.0.0-SNAPSHOT"
New-Item -ItemType Directory -Force -Path $dest
Get-ChildItem -Recurse -Filter "*.jar" -Path "." |
    Where-Object { $_.FullName -match "\\target\\" -and $_.Name -notmatch "original" } |
    Copy-Item -Destination $dest
```

---

## Server Deployment

1. Stop the server.
2. Copy all 16 jars from the releases folder into `plugins/`.
3. Ensure `VestigiumLib-*.jar` is present (it must load at STARTUP before the others).
4. Start the server. Load order is:
   - STARTUP: VestigiumLib
   - POSTWORLD: all 15 sub-modules (order within POSTWORLD is not guaranteed)
5. On first run, each module seeds its default config files — review them in `plugins/<ModuleName>/` before going live.

---

## Soft Dependencies

Place these jars in `plugins/` to enable optional integrations (all are optional — absence is handled gracefully):
- WorldGuard + WorldEdit — for protection checks and schematic placement
- GriefPrevention — alternative protection provider
- LuckPerms — group/permission queries
- PlaceholderAPI — `%vestigium_*%` placeholders in other plugins

---

## Config Seeding on First Run

Each module extracts default config/data files if they don't already exist:

| Module | Seeded Files |
|---|---|
| VestigiumLib | `lore/*.yml` (5 files) |
| VestigiumMagic | `spells/*.yml` (6 spells) |
| VestigiumQuests | `quests/*.yml` (42 quests) |
| VestigiumStructures | `structures/*.yml` (5 definitions) |
| VestigiumEconomy | `loot/*.yml` (3 tables) |

All other modules create their data directory and a `config.yml` with sensible defaults on first enable.
