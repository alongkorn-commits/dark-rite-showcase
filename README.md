# DARK RITE — THREE REALMS

**2D top-down action RPG · Godot 4.8 / GDScript · Thai folklore-inspired dark fantasy**

A portfolio showcase of **Dark Rite**, a game and reusable RPG starter-kit project. Project owner: Alongkorn Kaeoklan. AI-assisted design, artwork, implementation and QA. The full source code and commercial source assets are maintained separately in a private repository.

![Guardian Sanctum](media/sanctum.png)

*Preview generated from actual game assets and draw-command layout QA; not a native GPU screenshot.*

## Project highlights

- Four-direction player animation, directional melee, projectiles, area abilities, mana and invulnerable dodge.
- Three distinct pixel-art realms, six encounters, 23 enemies and a telegraphed two-phase guardian encounter.
- Data-driven abilities, enemies, loot and encounter definitions with safe JSON validation.
- Four relic rarities, XP, leveling, equipment, consumables, shop and versioned checkpoints.
- Native 960×540 pixel-art canvas, HUD, minimap, cooldown feedback, original procedural ambience and SFX.
- Modular gameplay, presentation, configuration and save-system components.

| Rain Shrine | Drowned Crypt |
|---|---|
| ![Rain Shrine](media/shrine.png) | ![Drowned Crypt](media/crypt.png) |

## Engineering and validation

RC 0.9 was verified using Godot 4.8 Stable. The clean extracted package passed 34 automated assertions and an action-driven simulated playthrough through all three realms. The developer also successfully ran the game on Windows with Godot 4.8. Browser export and commercial release remain future milestones.

[Architecture and data design](docs/architecture.md)

## Release status

This repository is a **portfolio showcase**, not a downloadable source-code release or public playable distribution. The complete project, game art master files and commercial source package are private. A playable preview is planned after export validation.

![Title screen layout](media/title.png)
