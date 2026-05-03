# Project Vestigium

Project Vestigium is a Paper 1.21+ Minecraft plugin suite that layers a living, reactive world on top of a vanilla server — seasons, omen, factions, spells, custom mobs, dynamic quests, lore, and world events all interacting through a shared event bus.

## Module Index

| Module | Purpose |
|---|---|
| [VestigiumLib](VestigiumLib) | Shared APIs, event bus, utility classes |
| [VestigiumPlayer](VestigiumPlayer) | Player data, stat tracking, titles |
| [VestigiumMobs](VestigiumMobs) | Custom hostile variants, passive wildlife, minion system, named Wardens |
| [VestigiumMagic](VestigiumMagic) | Spells, mana, artifact items |
| [VestigiumNPC](VestigiumNPC) | Special NPCs, traveling characters, villager memory, doppelgangers |
| [VestigiumStructures](VestigiumStructures) | Structure registry, wandering dungeons, NPC/boss spawning |
| [VestigiumWorld](VestigiumWorld) | Cataclysms, living world, ecological memory, village expansion |
| [VestigiumQuests](VestigiumQuests) | Quest system, faction quests, daily/seasonal quests |
| [VestigiumLore](VestigiumLore) | Lore delivery, cipher fragments, Final Cartographer Chain |
| [VestigiumEconomy](VestigiumEconomy) | Dynamic market, shard currency, chest loot |
| [VestigiumCombat](VestigiumCombat) | Combo multipliers, parry, boss fight mechanics |
| [VestigiumAtmosphere](VestigiumAtmosphere) | Ambient sounds, particle effects, weather |
| [VestigiumCaves](VestigiumCaves) | Cave atmosphere, cave-specific mobs and events |
| [VestigiumNether](VestigiumNether) | Nether atmosphere, soul storms, nether mobs |
| [VestigiumOcean](VestigiumOcean) | Ocean depth system, tidal events, ocean mobs |
| [VestigiumEnd](VestigiumEnd) | Void corruption, dragon echo, end mobs |

## Core Concepts

- **[Architecture](Architecture)** — module dependency graph, load order, inter-plugin communication
- **[Omen System](Omen-System)** — the global omen score (0–1000) that drives cataclysms and gates spells/quests
- **[Season System](Season-System)** — real-time seasons affecting spawns, quests, prices, and world events
- **[Building and Deploying](Building-and-Deploying)** — Maven build order, local install, release workflow
- **[Developer Guide](Developer-Guide)** — contributing, branching strategy, commit style
- **[Resource Pack](Resource-Pack)** — CMD values, texture requirements, distribution guide
