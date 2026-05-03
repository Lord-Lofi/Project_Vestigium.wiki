# Season System

Seasons are real-time, each lasting **30 real-world days**. The SeasonAPI tracks the current season and fires `SeasonChangeEvent` via the EventBus when it transitions.

---

## Seasons

| Season | Duration | Key Effects |
|---|---|---|
| **Spring** | 30 days | Horses have 10% chance of Swift variant (+15% speed) |
| **Summer** | 30 days | Passive mobs near water spawn in larger herds (+10%) |
| **Autumn** | 30 days | Foxes spawn more frequently in forests; +10% HP at spawn |
| **Winter** | 30 days | Most passive land mobs spawn 30% slower; wandering dungeons migrate |

---

## Consuming Season Changes

```java
// Check current season
Season s = VestigiumLib.getSeasonAPI().getCurrentSeason();

// Subscribe to season transitions
VestigiumLib.getEventBus().subscribe(SeasonChangeEvent.class, event -> {
    Season prev    = event.getPreviousSeason();
    Season current = event.getCurrentSeason();
});
```

Modules that react to seasons:
- `PassiveMobManager` — spawn modifiers per season
- `WanderingDungeonManager` — migrates dungeons on `SeasonChangeEvent`
- `TravelingNPCManager` — spawns Nomadic Clans on `SeasonChangeEvent`
- `QuestTracker` — marks seasonal quests available/expired
- `DynamicMarketManager` — adjusts prices by season

---

## Tidal Clock

The tidal clock runs a **12-hour real-time cycle** with 12 phases (one per hour). `TidalChangeEvent` is fired each phase transition.

```java
TidalPhase tp = VestigiumLib.getSeasonAPI().getCurrentTidalPhase();
```

Used by `TidalEventManager` (VestigiumOcean) to trigger tidal world events (high tide flooding, kelp bloom, ocean mob surges).

---

## Seasonal Quests

The QuestRegistry seeds one quest per season:
- `seasonal_spring` — gather 3 Swift Horse specimens
- `seasonal_summer` — survey 5 ocean biome chunks
- `seasonal_autumn` — collect 10 autumn fox pelts
- `seasonal_winter` — survive a winter blizzard cataclysm event

Seasonal quests are only active during their respective season. QuestTracker expires them automatically on `SeasonChangeEvent`.

---

## PlaceholderAPI

| Placeholder | Value |
|---|---|
| `%vestigium_season%` | Current season name (e.g. `WINTER`) |
