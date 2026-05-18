# VestigiumEconomy

Dynamic market pricing, the shard currency system, and chest loot tables.

---

## Dynamic Market

`DynamicMarketManager` adjusts trade prices across all villager trades based on:
- Current season (SeasonAPI)
- Server-wide supply/demand (tracked via trade events)
- Faction reputation (via PDC `vestigium:rep_<faction>`)

Prices are recalculated on `SeasonChangeEvent` and when a player completes a significant number of trades. `shutdown()` is called from `VestigiumEconomy.onDisable()`.

---

## Shard Currency

Shards are the Vestigium rare currency, awarded by quests and loot tables. They are stored as an INTEGER in each player's PDC.

`TreasureManager` integrates shard bonuses into chest loot: rare rolls have a chance to include shards in addition to item drops.

---

## Treasure (Chest Loot)

`TreasureManager` intercepts right-click on chests tagged with `vestigium:loot_table`. On first open:
1. Looks up the loot table by ID
2. Rolls weighted random items from the table
3. Populates the chest inventory
4. Marks the chest `vestigium:ve_looted = 1` (never re-rolls)

### Built-in Loot Tables

Seeded to `plugins/VestigiumEconomy/loot/*.yml` on first run:

| Table ID | Location Type | Notable Drops |
|---|---|---|
| `common_ruin` | Surface ruins | Common tools, food, small shard amounts |
| `ancient_vault` | Deep structures | Rare materials, large shard amounts, artifact hints |
| `cartographer_cache` | Cartographer structures | Maps, lore fragments, cipher keys |

### Adding Loot Tables

```yaml
id: my_table
rolls: 3          # number of item picks per open
entries:
  - material: DIAMOND
    weight: 5
    minAmount: 1
    maxAmount: 2
  - material: EMERALD
    weight: 20
    minAmount: 1
    maxAmount: 5
  - shards: 50
    weight: 10
```

---

## Tempered Gear

`TemperManager` — applies elemental tempers to weapons and armor at a **Smithing Table**. Hold gear (main hand) + temper shard (off hand), then right-click any Smithing Table. One temper per item; remove by salvaging.

### Temper Catalogue

| Temper | Display | CMD | Effect |
|---|---|---|---|
| `frost` | §bFrost Temper | 50001 | 35% chance to Slow the target on hit |
| `blaze` | §6Blaze Temper | 50002 | 30% chance to ignite the target on hit |
| `tide` | §3Tide Temper | 50003 | +40% weapon damage while submerged |
| `void` | §8Void Temper | 50004 | 10% chance to pull the target toward you on hit (1-tick delayed velocity) |
| `growth` | §aGrowth Temper | 50005 | Killing an enemy grants Regeneration I (3s) |
| `storm` | §eStorm Temper | 50006 | +2 damage while sprinting |

**Shard base item:** Amethyst Shard with matching CMD. PDC: `vestigium:temper_material` STRING on shard; `vestigium:temper` STRING on tempered gear.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vetemper list` | — | List all tempers with effects |
| `/vetemper inspect` | — | Show temper on held item |
| `/vetemper give <type> [player]` | `vestigium.temper.admin` | Give a temper shard |

---

## Component Weapons

`ComponentWeaponManager` — assemble a custom blade from three parts at an **Anvil**. Hold the blade (main hand), have a hilt and core anywhere in inventory, then right-click any Anvil. All three components are consumed; a Component Sword (DIAMOND_SWORD, CMD 50017) is produced.

### Components

**Blades**

| Component | CMD | Effect |
|---|---|---|
| Serrated Blade | 50007 | +1.5 base damage |
| Hollow Blade | 50008 | 20% chance to ignore armor on hit |
| Resonant Blade | 50009 | Hits apply Darkness (2s) to target |

**Hilts**

| Component | CMD | Effect |
|---|---|---|
| Wrapped Hilt | 50010 | Reduces attack cooldown by 10% |
| Counterweight Hilt | 50011 | +0.5 knockback on hit |
| Runic Hilt | 50012 | Unlocks a **third** rune inscription slot |

**Cores**

| Component | CMD | Effect |
|---|---|---|
| Ember Core | 50013 | Kills restore 2 HP |
| Soul Core | 50014 | Critical hits apply Wither I (2s) to target |
| Shadow Core | 50015 | 20% chance to grant Invisibility (1s) on kill |

**Runic Hilt note:** The assembled weapon gets `vestigium:runic_hilt` BYTE PDC, which `RuneManager` respects to allow up to 3 rune inscriptions instead of 2.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vecomponent list` | — | List all component types |
| `/vecomponent give <type> [player]` | `vestigium.component.admin` | Give a component item |

---

## Salvage System

`SalvageManager` — right-click any **Grindstone** while holding Vestigium-tagged gear (main hand) to break it down. Drops at player's feet.

### Recovery Chances

| Material | Condition |
|---|---|
| Base material (1×) | Always |
| Temper shard | 60% chance if item was tempered |
| Rune item (per rune) | 50% chance per rune inscribed |
| Component (per slot) | 75% chance per blade/hilt/core |

### Cursed Items

Items with `vestigium:cursed` BYTE PDC have a **25% chance** to release a hex zone on salvage: Wither I + Weakness I applied to all living entities within 4 blocks for 5 seconds, with SOUL particles and ambient sound.

---

---

## Runic Crafting

A secondary gear progression system using mob-specific drops. Runes inscribe custom combat properties onto weapons and armor, independent of vanilla enchanting.

### Inscription

Hold inscribable gear in your **main hand** and a rune in your **off hand**, then right-click any **Stonecutter**. Up to **2 runes** per item. Each inscription:
- Adds the rune ID to a `vestigium:runes` comma-delimited STRING PDC key on the item
- Adds a `§8◆ ` lore line describing the effect

### Rune Catalogue

| Rune | Display | Source | Drop % | Effect |
|---|---|---|---|---|
| `warding` | §6Rune of Warding | Skeleton | 5% | 15% chance to reflect 3 damage to attacker on being hit |
| `venom` | §aRune of Venom | Spider / Cave Spider | 8% | 20% chance to apply Poison I (3s) on weapon hit |
| `resilience` | §cRune of Resilience | Zombie | 6% | Once per 60s: fully absorb a hit of 6+ final damage |
| `thunder` | §eRune of Thunder | Creeper | 10% | Killing blow: Slowness I (3s) to all enemies within 4 blocks |
| `deep` | §bRune of the Deep | Drowned | 8% | 40% reduced raw damage while submerged |
| `swiftness` | §fRune of Swiftness | Blaze | 7% | Kill grants Speed I (4s) |
| `sight` | §dRune of Sight | Phantom | 12% | Night Vision refreshed every second while health ≤ 10 HP |
| `sculk` | §9Rune of Sculk | Warden | 3% | 50% chance to cancel Warden target acquisition per update |

### Implementation Notes

- `RuneDropListener` — adds rune items on `EntityDeathEvent` (player-kill only)
- `RuneEffectHandler` — handles Warding/Venom/Deep/Resilience via `EntityDamageByEntityEvent`; Thunder/Swiftness via `EntityDeathEvent`; Sculk via `EntityTargetLivingEntityEvent`; Warding uses a per-player `reflecting` set to prevent infinite damage reflection loops
- Resilience uses a `Map<UUID, Long>` cooldown (60 000 ms); checks `event.getFinalDamage()` after Deep has reduced raw damage
- Sight uses a 20-tick `BukkitRunnable` in `RuneManager` that refreshes Night Vision (60 ticks) for online players with the rune equipped and health ≤ 10

### Commands

| Command | Permission | Description |
|---|---|---|
| `/verunic list` | — | List all runes with effects and drop sources |
| `/verunic inspect` | — | Show runes inscribed on held item |
| `/verunic give <rune> [player]` | `vestigium.runic.admin` | Give a rune item |
| `/verunic remove <1\|2>` | `vestigium.runic.admin` | Remove a rune from held item by slot |

---

## Alchemy Expansion

Multi-ingredient flask brewing at registered Alembic stations. Effects are hidden until consumed — you know which recipe you brewed, but not which outcome from the pool was selected.

### Flask Mechanics

- **Unknown until consumed** — flask displays `§8?? [Recipe Name] ??` with lore `Effect: unknown until consumed`
- **Failure chance** — per-recipe percentage; failed batches show `[Corrupted Batch]` in lore and apply negative effects
- **Reveal** — on `PlayerItemConsumeEvent`: event cancelled, effects applied manually, reveal message sent, one GLASS_BOTTLE returned
- **CMD 30001** — reserved for flask resource pack texture (GLASS_BOTTLE base)

### Recipes

| Recipe | Display | Ingredients | Fail % | Success Outcomes | Failure |
|---|---|---|---|---|---|
| `echo_draught` | §9Echo Draught | Echo Shard ×1, Glowstone Dust ×2, Fermented Spider Eye ×1 | 20% | Night Vision 10m / Night Vision 10m + Speed I 30s | Blindness 30s + Nausea 10s |
| `verdant_tonic` | §aVerdant Tonic | Vine ×4, Honey Bottle ×1, Spider Eye ×2 | 25% | Regen II 2m / Speed II 2m / Regen I + Speed I 4m | Poison II 10s + Slowness II 15s |
| `void_serum` | §8Void Serum | Chorus Fruit ×3, End Stone ×4, Ender Pearl ×1 | 15% | Resistance I + Slow Fall 5m / Slow Fall 8m | Levitation II 10s + Blindness 15s |
| `tidal_essence` | §3Tidal Essence | Prismarine Shard ×4, Kelp ×8, Nautilus Shell ×1 | 20% | Water Breathing 15m / Dolphin's Grace + Water Breathing 5m / Conduit Power 3m | Mining Fatigue + Slowness 30s |
| `ember_flask` | §6Ember Flask | Blaze Powder ×4, Magma Cream ×2, Fire Charge ×1 | 30% | Fire Resistance 10m / Strength I + Fire Res 5m / Strength II 3m | Wither I 10s + Weakness 30s |
| `warden_ichor` | §5Warden Ichor | Echo Shard ×3, Sculk Catalyst ×2, Sculk Vein ×8 | 35% | Strength II 10m / Resistance + Night Vision / Invisibility + Strength I 5m | Darkness + Weakness II 2m + Wither II 30s |

### Implementation Notes

- `AlchemyManager` — `PlayerInteractEvent` HIGH on registered Brewing Stand; `PlayerItemConsumeEvent` HIGH for flask consumption
- Effects encoded as `"TYPE:durationTicks:amplifier,..."` in `vestigium:alchemy_effect` STRING PDC; decoded via `Registry.EFFECT.get(NamespacedKey.minecraft(...))`
- `vestigium:alchemy_failed` BYTE — 1 if corrupted batch
- Station persistence: `plugins/VestigiumEconomy/alchemy_stations.yml`

### Commands

| Command | Permission | Description |
|---|---|---|
| `/vealchemy recipes` | — | List all recipes with ingredients and failure chances |
| `/vealchemy brew <id>` | — | Attempt to brew at the nearest station (checks inventory) |
| `/vealchemy station give [player]` | `vestigium.alchemy.admin` | Give the Alembic Set designator item (CMD 40004) |
| `/vealchemy station remove` | `vestigium.alchemy.admin` | Unregister the looked-at Brewing Stand |
| `/vealchemy station list` | `vestigium.alchemy.admin` | List all registered Alembic stations |

---

## Ritual Crafting

Six high-tier items crafted at Crying Obsidian blocks registered as ritual stations. Each recipe may require a minimum omen score, a specific season, or night-only timing.

### Recipes

| Item | Display | Ingredients | Condition | Effect |
|---|---|---|---|---|
| `warden_heart` | §5Warden's Heart | Echo Shard ×2, Sculk Catalyst, Amethyst Block | Omen ≥ 600 · Night | 5-min Warden target suppression; 10-min recharge |
| `omen_candle` | §6Omen Candle | Candle ×3, Blaze Powder ×2, Sculk Sensor | Omen ≥ 200 | 2-min buff scaled to omen: ≥600→Str II, ≥400→Str I, ≥200→Speed I, else Regen I; 30-min cooldown |
| `ancient_compass` | §bAncient Compass | Compass, Echo Shard, Amethyst Shard ×2, Nautilus Shell | — | Right-click: readout of omen / effective omen / next threshold / season / tidal phase; 5-min cooldown |
| `season_lens` | §aSeason Lens | Glass Pane ×4, Amethyst Shard ×2, Blaze Rod | — | 3-min buff: Spring→Regen I, Summer→Str I, Autumn→Fire Res, Winter→Resistance I; 20-min cooldown |
| `soul_lantern` | §fSoul Lantern | Lantern, Blaze Powder ×2, Bone ×4, Soul Sand ×2 | Night | Passive while held: Glowing + Slowness I to Monsters within 6 blocks every second |
| `void_extract` | §8Void Extract | Ender Pearl ×2, Sculk ×8, Chorus Fruit ×3 | Omen ≥ 400 | Teleports 50–200 blocks randomly, Blindness II 3s, −30 omen; single-use |

### Implementation Notes

- `RitualManager` — `PlayerInteractEvent` HIGH priority on tagged Crying Obsidian; `PlayerInteractEvent` NORMAL priority on held ritual items
- Warden Heart: `Map<UUID, Long> wardenHeartActive`; checked in `EntityTargetLivingEntityEvent` (Warden → Player cancel)
- Soul Lantern: 20-tick `BukkitRunnable`; `Monster` interface for hostile-mob check
- Cooldowns stored as `vestigium:ritual_cooldown` LONG PDC on the item (survive server restarts)
- Station persistence: `plugins/VestigiumEconomy/ritual_stations.yml`

### Commands

| Command | Permission | Description |
|---|---|---|
| `/veritual recipes` | — | List all recipes with ingredients and conditions |
| `/veritual station set <id>` | `vestigium.ritual.admin` | Tag looked-at Crying Obsidian block as a station |
| `/veritual station remove` | `vestigium.ritual.admin` | Unregister the looked-at station |
| `/veritual station list` | `vestigium.ritual.admin` | List all registered stations |
| `/veritual give <recipe> [player]` | `vestigium.ritual.admin` | Give a ritual item |

---

## Black Market

`BlackMarketManager` — a hidden Wandering Trader NPC gated behind **notoriety ≥ 75** (Notorious or Most Wanted). Players below that threshold are turned away. Right-clicking a registered broker opens the native merchant trade GUI with five custom offers.

### Gate

Notoriety read from `vestigium:notoriety` INTEGER PDC on the player. Threshold: 75.

### Offers

| Item | Price | Effect |
|---|---|---|
| Elusive Tincture | 5 Emeralds | On consume: Invisibility III (5m) + Speed II (3m) |
| Shadow Powder | 8 Gold Nuggets | Right-click to use: AoE Blindness II + Slowness I to all entities within 4 blocks for 5s |
| Forger's Brand | 3 Emeralds | Right-click with Vestigium gear in off hand: applies `vestigium:cursed` tag (triggers hex zone on salvage) |
| Syndicate Token | 10 Emeralds | On consume: stamps `vestigium:syndicate_expire` LONG in player PDC for 15 minutes |
| Warden's Eye | 15 Emeralds | Right-click: reveals nearest Named Warden's name + coordinates; 30-min cooldown stored in item PDC |

### NPC Setup

Broker is a Wandering Trader tagged with `vestigium:black_market` BYTE PDC. Set `AI=false`, `persistent=true`, `invulnerable=true`. Location persisted to `black_market.yml`.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/veblackmarket spawn` | `vestigium.blackmarket.admin` | Spawn a broker at your location |
| `/veblackmarket remove` | `vestigium.blackmarket.admin` | Remove nearest broker (within 8 blocks) |
| `/veblackmarket list` | `vestigium.blackmarket.admin` | List all registered broker locations |

---

## Artificer NPC

`ArtificerManager` — a persistent Villager NPC that reforges Vestigium-tagged gear in exchange for physical **Vestige Shard** items from the player's inventory.

### Reforge Services

| Service | Cost | Effect |
|---|---|---|
| `temper` | 5 shards | Removes `vestigium:temper` PDC from item; strips temper lore line |
| `runes` | 3 shards per rune | Strips `vestigium:runes` PDC, removes rune lore lines, returns each rune as a physical item |
| `artisan` | 8 shards | Adds `vestigium:artisan_bonus` BYTE PDC; +0.5 base damage (once per item, permanent) |

**Usage:** right-click Artificer while holding Vestigium gear → see menu; then `/veartificer reforge <service>` to execute (player must still be within 10 blocks).

### NPC Setup

Villager tagged with `vestigium:artificer` BYTE PDC. Mason profession, Plains type, `AI=false`, `persistent=true`, `invulnerable=true`. Location persisted to `artificer_stations.yml`.

### Commands

| Command | Permission | Description |
|---|---|---|
| `/veartificer reforge <temper\|runes\|artisan>` | — | Execute a reforge (must be near Artificer) |
| `/veartificer spawn [name]` | `vestigium.artificer.admin` | Spawn Artificer at your location |
| `/veartificer remove` | `vestigium.artificer.admin` | Remove nearest Artificer (within 8 blocks) |
| `/veartificer list` | `vestigium.artificer.admin` | List all registered Artificer locations |

---

## Relic Binding

`RelicManager` — bind any item to a specific player so it persists through death and cannot be dropped or transferred.

**PDC key:** `vestigium:relic_owner` STRING (player UUID) on item.

**Behaviour:**
- Bound items are removed from the death-drop list and cached in `relic_cache.yml` (serialised as `ItemStack.serialize()` maps).
- On respawn the items are returned 5 ticks later (delayed to allow inventory init).
- Other players cannot pick up a bound item lying on the ground.
- Hopper/dispenser item movement is blocked for bound items.
- Lore line added on bind: `§8✦ §6Relic §8— §7Bound to §f<playerName>`.

| Command | Permission | Description |
|---|---|---|
| `/verelic bind [player]` | `vestigium.relic.admin` | Bind the target's held item (or your own if no player given) |
| `/verelic unbind` | `vestigium.relic.admin` | Remove relic binding from held item |
| `/verelic info` | — | Show binding status of held item |

---

## Shrine Blessings

`ShrineBlessingManager` — register any block as a blessing shrine. Players right-click to receive a one-time buff with a per-shrine, per-player cooldown.

**Shrine types:**

| Type | Blessing | Cooldown |
|---|---|---|
| VALOR | Strength II (3 min) + Resistance I (3 min) | 30 min |
| TIDE | Water Breathing (15 min) + Dolphin's Grace (5 min) | 20 min |
| RESONANT | Night Vision (10 min) + darkness-resistance window (`vestigium:resonant_shrine_expire` LONG, 15 min) | 45 min |
| GROWTH | Regeneration II (2 min) + Saturation (30s) | 25 min |
| VOID | Slow Falling (5 min) + Resistance I (3 min) | 35 min |

Cooldowns are stored as a single encoded STRING in player PDC (`vestigium:shrine_cd`) to avoid proliferating PDC keys.

Persistence: `shrine_stations.yml` (block coordinate keys `"world:x:y:z"`).

| Command | Permission | Description |
|---|---|---|
| `/veshrine set <type>` | `vestigium.shrine.admin` | Register the targeted block (up to 5 blocks away) as a shrine |
| `/veshrine remove` | `vestigium.shrine.admin` | Unregister the targeted shrine block |
| `/veshrine list` | `vestigium.shrine.admin` | List all registered shrines |
| `/veshrine types` | — | List all shrine types and their blessings |

---

## Titan Bone Materials

`TitanBoneManager` — 7 biome-specific rare crafting components dropped from mobs killed in matching biomes. Intended as ingredients for future Titan Gear, Waystone fuel, and other high-tier recipes.

**PDC key:** `vestigium:titan_bone` STRING (bone type id) on item. All bones use BONE material.

| Bone | CMD | Source Biome | Standard Mob |
|---|---|---|---|
| Amber Titan Bone | 60001 | Savanna / Plains | Zombie, Pillager |
| Aqua Titan Bone | 60002 | Ocean / Beach | Drowned, Guardian, Elder Guardian |
| Crimson Titan Bone | 60003 | Nether Wastes / Crimson Forest | Wither Skeleton |
| Pale Titan Bone | 60004 | Desert / Badlands | Husk, Zombie |
| Verdant Titan Bone | 60005 | Jungle | Ocelot, Parrot, Spider |
| Crystal Titan Bone | 60006 | The End | Enderman |
| Volcanic Titan Bone | 60007 | Basalt Deltas / Soul Sand Valley | Magma Cube |

**Drop rates:**
- Named Warden (`vestigium:named_warden` BYTE PDC): **10%** chance, random bone type.
- Standard biome mob: **2%** chance.

| Command | Permission | Description |
|---|---|---|
| `/vetitanbone list` | — | List all bone types and their source biomes |
| `/vetitanbone give <type> [player]` | `vestigium.titanbone.admin` | Give a Titan Bone to a player |

---

## Divine Artifacts

`DivineArtifactManager` — five powerful passive items. All stored with `vestigium:divine_artifact` STRING PDC (the artifact's id). A 20-tick passive task runs for all online players.

| Artifact | Material | CMD | Ability |
|---|---|---|---|
| Undying Shield | Shield | 60008 | Survive a killing blow at 1 HP once per 10 min. Triggers TOTEM_OF_UNDYING particles + Resistance V (5s). |
| Crown of Seasons | Golden Helmet | 60009 | While worn: Spring → Regen I, Summer → Strength I, Autumn → Fire Resistance, Winter → Resistance I. Refreshed every 20 ticks. |
| Tide Caller's Pearl | Nautilus Shell | 60010 | **Passive:** Conduit Power while submerged and holding. **Active (right-click):** AoE Water Breathing (3 min) to all players within 5 blocks; costs 30 omen; 10-min item cooldown. |
| Resonance Core | Echo Shard | 60011 | While held in the Deep Dark: AoE Regen I pulse to players within 8 blocks every 30 s. |
| Void Compass | Compass | 60012 | **Passive:** sets `vestigium:void_compass` BYTE in player PDC while held (omen suppression hook). **Active (right-click):** displays current omen, effective omen, season, and tidal phase. |

**PDC keys (player):**
- `vestigium:undying_expire` LONG — Undying Shield recharge expiry timestamp.
- `vestigium:resonance_core_pulse` LONG — last Resonance Core pulse timestamp.
- `vestigium:void_compass` BYTE — set while Void Compass is held; cleared when not.
- `vestigium:divine_artifact_cd` LONG — stored in item PDC for Tide Caller's Pearl active cooldown.

| Command | Permission | Description |
|---|---|---|
| `/vedivine list` | — | List all divine artifact types |
| `/vedivine give <type> [player]` | `vestigium.divine.admin` | Give a divine artifact to a player |

---

## Resonant Artifact

`ResonantArtifactManager` — a passive sculk-bloom amplifier held in the Deep Dark.

**Item:** Echo Shard, CMD 60013. **PDC:** `vestigium:resonant_artifact` BYTE on item.

**Behaviour:** A 200-tick (10 s) repeating task checks all online players. If a player holds the artifact (main or off hand) while standing in a `DEEP_DARK` biome, there is a **25% chance** of triggering a sculk bloom burst:
- Spawns 8 `SCULK_SOUL` particles at the player's location.
- Plays `BLOCK_SCULK_SENSOR_CLICKING` (quiet, low pitch).
- Sends `§9◈ §8The sculk stirs...` as an action bar message.

**Player PDC flag:** `vestigium:resonant_artifact_held` BYTE — set to 1 while the artifact is held, cleared when not. `AncientCityEventManager` may read this key in future to boost its own bloom rate.

| Command | Permission | Description |
|---|---|---|
| `/veresonant give [player]` | `vestigium.resonant.admin` | Give a Resonant Artifact to a player |

---

## Placing Loot Chests

Tag a chest after placing it (admin command or in-world with a permission-gated tool):

```
/vecon loot set <tableId>
```

This writes `vestigium:loot_table = "<tableId>"` to the chest's PDC. The chest will roll on first player interaction.
