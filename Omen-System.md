# Omen System

The omen score is a server-wide gauge (0–1000) of supernatural pressure. It is the primary driver for cataclysm triggers, spell gating, quest prerequisites, and narrative escalation.

---

## Score and Tiers

| Range | Tier | Auto-triggered Events |
|---|---|---|
| 0–199 | Calm | — |
| 200–399 | Unsettled | Small cataclysm events eligible |
| 400–599 | Ominous | Earthquake, Blood Moon eligible |
| 600–799 | Dire | Planar Rift eligible |
| 800–999 | Catastrophic | Astral Convergence eligible |
| 1000 | Herobrine | Herobrine cataclysm triggered |

The CataclysmManager subscribes to `OmenThresholdEvent` and may automatically start an event when the score crosses a tier boundary while ascending.

---

## Effective Score (Night Multiplier)

At night the effective omen score is `raw × 1.25`. Systems that gate on omen (SpellCaster, QuestTracker, FinalCartographerChain) use `getEffectiveOmenScore()`, so the same spell that requires omen 200 becomes reachable with a raw score of only 160 at night.

```java
double effective = VestigiumLib.getOmenAPI().getEffectiveOmenScore();
```

---

## Decay

Omen decays passively at **–1 per hour** of server uptime when no players are online or active. This ensures the score eventually resets between sessions without requiring manual intervention.

---

## Adding Omen

Omen is added by game events. Each module calls `OmenAPI.addOmen(amount)` at relevant moments:

| Event | Amount |
|---|---|
| Named Warden killed | +100 |
| Ancient Zombie killed | +5 |
| Lore fragment discovered | +10 |
| Cataclysm survived (CataclysmEndEvent) | +20 |
| Spell cast (high-power) | +1–5 |
| Boss kill | varies |

These values are defined in each module's event handler — search for `addOmen` to find all callsites.

---

## OmenThresholdEvent

Fired by OmenAPI whenever the score crosses a tier boundary in either direction.

```java
VestigiumLib.getEventBus().subscribe(OmenThresholdEvent.class, event -> {
    double score      = event.getScore();
    boolean ascending = event.isAscending();
});
```

Used by:
- `CataclysmManager` — triggers auto-events on ascending crosses
- `QuestTracker` — marks SURVIVE quests eligible when score rises above required tier

---

## Spells and Omen Gating

Each `SpellDefinition` has an `omenRequired` field. `SpellCaster.tryCast()` checks the effective score before allowing casting:

```
"The omen is not strong enough to cast <spell>."
```

This means high-power spells (Bolt, Burst) become castable at lower raw omen during night, creating a natural risk/reward at nighttime.

---

## PlaceholderAPI

| Placeholder | Value |
|---|---|
| `%vestigium_omen%` | Raw score (0–1000) |
| `%vestigium_omen_effective%` | Night-adjusted score |
| `%vestigium_omen_tier%` | Tier name |
