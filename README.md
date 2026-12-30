# DARK RITE — THREE REALMS

**2D top-down action RPG · Godot 4.8 / GDScript · Thai folklore-inspired dark fantasy**

A portfolio showcase of **Dark Rite**, a game and reusable RPG starter-kit project. Project owner: Alongkorn Kaeoklan. AI-assisted design, original artwork, implementation, and QA. The full game source and commercial asset masters are maintained separately in a private repository.

![Choose your discipline — native game capture](media/class_selection.png)

*Actual Godot 4.8 screenshot on Windows, not a concept render.*

## Three disciplines, three play styles

| Black Magic | Relic Master | Temple Priest |
| :-- | :-- | :-- |
| Rapid cursed blade, Crescent, ranged Seal, soul absorption, Dark Bloom. | Quick ritual baton, place armed charms, trigger traps when spirits touch them, slow and recover resources. | Long-range prayer bolts, measured incantation wind-up, piercing lance, healing and Sanctuary. |

Each discipline has its own character art, four abilities, illustrated VFX, and gameplay mechanics. The class selection screen supports keyboard and mouse. New checkpoints preserve the chosen class while older checkpoints remain compatible.

![Native class combat screenshots](media/class_battle.png)

## Project highlights

- Four-direction character animation, directional melee, ranged and area attacks, tactical traps, channeling, healing, mana, and invulnerable dodge.
- Three pixel-art realms, six encounters, 23 spirits, and a telegraphed two-phase guardian encounter.
- Expanding combat art library: hand-illustrated-style original AI-generated sprite sheets, dedicated keyframes, interpolated transforms and opacity, and class-specific artwork.
- Data-driven dark-magic abilities, enemy and encounter definitions with safe validation; separate class rules and skill sets.
- Four relic rarities, XP, leveling, equipment, consumables, merchant camps, and versioned checkpoints.
- Native 960×540 pixel-art canvas, HUD, minimap, cooldown / chanting feedback, original procedural ambience and SFX.

![Native combat VFX comparison](media/combat_vfx.png)

## Three realms

| Rain Shrine | Drowned Crypt | Guardian Sanctum |
|---|---|---|
| ![Rain Shrine](media/shrine.png) | ![Drowned Crypt](media/crypt.png) | ![Guardian Sanctum](media/sanctum.png) |

*These earlier realm previews are layout-QA compositions from the game assets; the class and combat screenshots above are native GPU captures.*

## Engineering and validation

Godot 4.8 Stable (Windows, GL Compatibility). Automated regression suites for gameplay, VFX, class selection, trap triggers, spell channeling, healing, and save migration passed. Action-only simulated playthroughs completed all three realms, all 23 enemies, and both camps on each of the three classes.

[Architecture and data design](docs/architecture.md)

## Release status

This is a **portfolio showcase**, not a public source-code release or downloadable playable distribution. Game source, art masters and commercial package remain private. Browser export and a commercial release are planned after validation.
