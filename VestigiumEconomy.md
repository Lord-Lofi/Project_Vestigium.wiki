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

## Placing Loot Chests

Tag a chest after placing it (admin command or in-world with a permission-gated tool):

```
/vecon loot set <tableId>
```

This writes `vestigium:loot_table = "<tableId>"` to the chest's PDC. The chest will roll on first player interaction.
