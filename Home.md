# Project Vestigium

Project Vestigium is a Paper 1.21.11 Minecraft plugin suite that layers a living, reactive world on top of a vanilla server — seasons, omen, factions, spells, custom mobs, dynamic quests, lore, and world events all interacting through a shared event bus.

## Module Index

| Module | Purpose |
|---|---|
| [VestigiumLib](VestigiumLib) | Shared APIs (Omen, Season, Reputation, Lore, Particles, EventBus), PDC key registry, protection integration |
| [VestigiumPlayer](VestigiumPlayer) | Stat tracking, 10 titles, 24-achievement tree, notoriety, 7 utility items, epitaphs, heraldry, tool memory |
| [VestigiumMobs](VestigiumMobs) | 36+ custom mob variants, 5 Named Wardens, 2 world bosses, shadow fauna, mythic beasts, territorial wildlife, 6-type minion system |
| [VestigiumMagic](VestigiumMagic) | Spell casting, mana management, 5 artifact items |
| [VestigiumNPC](VestigiumNPC) | Villager memory + trade tiers, 18 traveling NPC types, 10 behaviors, dialogue tree system, doppelgangers, bounty boards, spy network, village politics |
| [VestigiumStructures](VestigiumStructures) | Structure registry, wandering dungeon (daily drift + seasonal jumps), Antecedent Waystone Network |
| [VestigiumWorld](VestigiumWorld) | Cataclysmic events, living-world behaviours, ecological memory, village expansion |
| [VestigiumQuests](VestigiumQuests) | 42 quests across 6 factions, season gates, daily repeatables, multi-stage chains, prerequisite gating |
| [VestigiumLore](VestigiumLore) | Resonant/End/Nether terminals, three-civilization cipher system, campfire stories, Messages in a Bottle, Server Memory Tome |
| [VestigiumEconomy](VestigiumEconomy) | Vestige Shard currency, faction markets, runic crafting, ritual crafting, alchemy, tempered gear, component weapons, salvage, relics, shrines, titan bones, divine artifacts, forgery system, Black Market, Artificer NPC |
| [VestigiumCombat](VestigiumCombat) | Combo system, custom status effects, combat state tracking |
| [VestigiumAtmosphere](VestigiumAtmosphere) | Ancient city events, overworld night events, sky events (meteors/aurora/eclipse/starfall), weather overlays, ambient particle engine |
| [VestigiumCaves](VestigiumCaves) | Cave atmosphere, cave-specific mob variants, underground events |
| [VestigiumNether](VestigiumNether) | 6 atmospheric systems, Soul Road Navigation, Wither Skeleton behavioral response, Bastion Politics and Piglin Lords, piglin faction quests |
| [VestigiumOcean](VestigiumOcean) | Drowned Civilization (4-tier underwater site system), ocean depth pressure, tidal events, ocean mob variants |
| [VestigiumEnd](VestigiumEnd) | 7 biome zones with distinct Enderman behaviour, 8 End structure types, End lore systems (dragon dialogue, convergence, witness chain), void corruption, End atmosphere |

## Core Concepts

- **[Architecture](Architecture)** — module dependency graph, load order, inter-plugin communication, permissions
- **[Omen System](Omen-System)** — the global omen score (0–1000) that drives cataclysms and gates spells/quests
- **[Season System](Season-System)** — real-time seasons affecting spawns, quests, prices, and world events
- **[Building and Deploying](Building-and-Deploying)** — Maven build order, local install, release workflow
- **[Developer Guide](Developer-Guide)** — contributing, branching strategy, commit style
- **[Resource Pack](Resource-Pack)** — CMD values, texture requirements, distribution guide
