# Resource Pack

The Vestigium resource pack drives all custom item visuals via Minecraft's **Custom Model Data (CMD)** system. It is a standalone `.zip` that players install manually from the server description or a download link.

---

## Pack Structure

```
resourcepack/
├── pack.mcmeta
├── pack.png                          ← 64×64 icon (⭐ needs artist)
└── assets/
    ├── minecraft/
    │   └── models/item/              ← Vanilla item overrides (CMD predicates)
    │       ├── glass.json
    │       ├── golden_helmet.json
    │       ├── ender_eye.json
    │       ├── trial_key.json
    │       └── spyglass.json
    └── vestigium/
        ├── models/item/              ← Custom model definitions
        │   ├── soul_mirror.json
        │   ├── hollow_crown.json
        │   ├── wayfarer_orb.json
        │   ├── antecedent_key.json
        │   └── tidal_lens.json
        ├── textures/item/            ← Artifact textures (⭐ needs artist)
        │   ├── TEXTURES_NEEDED.txt   ← Per-texture briefs
        │   ├── soul_mirror.png       (missing)
        │   ├── hollow_crown.png      (missing)
        │   ├── wayfarer_orb.png      (missing)
        │   ├── antecedent_key.png    (missing)
        │   └── tidal_lens.png        (missing)
        └── sounds/                   ← Custom ambient audio (⭐ needs audio)
```

---

## Pack Metadata

`pack.mcmeta` targets format 34 with broad compatibility:

```json
{
  "pack": {
    "pack_format": 34,
    "supported_formats": { "min_inclusive": 34, "max_inclusive": 46 },
    "description": "§5Vestigium §7— artifacts, custom items, and atmosphere"
  }
}
```

Format 34 = Minecraft 1.21. `max_inclusive: 46` allows the pack to load on future versions without a red warning.

---

## Artifact CMD Values

All five artifacts are wired end-to-end: `ArtifactManager` sets CMD on the `ItemMeta`, the vanilla item override file routes the CMD to a Vestigium model, and the model references a Vestigium texture.

| Artifact | CMD | Base Item | Texture file |
|---|---|---|---|
| Soul Mirror | 10001 | `glass` | `vestigium:item/soul_mirror` |
| Hollow Crown | 10002 | `golden_helmet` | `vestigium:item/hollow_crown` |
| Wayfarer's Orb | 10003 | `ender_eye` | `vestigium:item/wayfarer_orb` |
| Antecedent Key | 10004 | `trial_key` | `vestigium:item/antecedent_key` |
| Tidal Lens | 10005 | `spyglass` | `vestigium:item/tidal_lens` |

CMD values are set in `ArtifactManager.createArtifact()` via `meta.setCustomModelData(def.customModelData())`.

### How a vanilla override works

`assets/minecraft/models/item/glass.json`:

```json
{
  "parent": "minecraft:block/glass",
  "overrides": [
    { "predicate": { "custom_model_data": 10001 }, "model": "vestigium:item/soul_mirror" }
  ]
}
```

This tells the game: *if this glass item has CMD 10001, render `vestigium:item/soul_mirror` instead of the default glass model.*

---

## Texture Requirements

All textures must be **16×16 RGBA PNG**. Briefs are in `resourcepack/assets/vestigium/textures/item/TEXTURES_NEEDED.txt`:

| File | Suggested style |
|---|---|
| `soul_mirror.png` | Mirror/glass motif, white/silver tones |
| `hollow_crown.png` | Dark gold crown with void-black hollow eye |
| `wayfarer_orb.png` | Glowing green/teal orb with map fragment inside |
| `antecedent_key.png` | Ornate ancient key, purple/dark motif |
| `tidal_lens.png` | Spyglass lens with teal/blue ocean tones |

Once all 5 PNGs are placed in the textures folder, delete `TEXTURES_NEEDED.txt`.

---

## Mob Variant Textures (Planned)

Entity retextures go in `assets/minecraft/textures/entity/`. Each file must match the vanilla UV layout for that mob type. Priority candidates:

| Variant | Entity type | Target file |
|---|---|---|
| Wailing Phantom | phantom | `entity/phantom.png` |
| Corrupted Endermite | endermite | `entity/endermite.png` |
| Ancient Zombie | zombie | `entity/zombie/zombie.png` |
| Void Walker Enderman | enderman | `entity/enderman/enderman.png` |

These are cosmetic only — behavior is driven entirely by PDC tags in code.

---

## Custom Sounds (Planned)

Custom ambient sounds go in `assets/vestigium/sounds/<category>/` as `.ogg` files, then registered in `assets/vestigium/sounds.json`:

```json
{
  "ambient.caves.echo_drone": {
    "sounds": ["vestigium:ambient/caves/echo_drone"]
  }
}
```

Code then references them as `"vestigium:ambient.caves.echo_drone"` in `world.playSound(...)` calls.

Modules that will use custom sounds: `VestigiumAtmosphere`, `VestigiumCaves`, `VestigiumNether`, `VestigiumOcean`.

---

## Distribution

1. Place all required textures and sounds into the `resourcepack/` folder.
2. Zip the entire `resourcepack/` directory: `vestigium-resourcepack.zip` (the `resourcepack/` folder itself should be the root of the zip).
3. Distribute via the server's resource pack URL field in `server.properties`, or as a direct download linked in the server description.

For testing without a server URL, players can drop the zip into `.minecraft/resourcepacks/` and enable it manually from the in-game resource pack menu.
