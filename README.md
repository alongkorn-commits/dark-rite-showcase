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

## Roguelite progression: build a different run

Level-ups pause combat and offer a choice of three weighted-random blessing cards. The pool has **22 gameplay-changing upgrades**: seven shared and five per discipline, with Common / Rare / Epic rarities and rank caps. Black Magic can gain a delayed echo slash, Relic Master can create chain-triggered trap explosions, and Temple Priest can reduce chant time or strengthen recovery. The build sheet displays active blessing ranks and effective combat statistics.

![Native blessing choice screen](media/blessing_choice.png)

![Native current build sheet](media/build_sheet.png)

## Three guardians inspired by Thai folklore

Each realm concludes with an original illustrated **two-phase boss**. Attacks have visible tells and real hit mechanics, followed by a vulnerability window where all three classes can deal additional damage.

| Rain Shrine | Drowned Crypt | Guardian Sanctum |
|---|---|---|
| **Krahang Wind Hunter**: telegraphed charge, crosswinds and a recoverable moving swoop. | **Krasue Lantern Queen**: fan volleys of spectral projectiles and staggered haunted floor zones. | **Yaksha Gatekeeper**: earth slam, expanding shockwaves and a stronger enraged phase. |

![Native boss encounter screenshots](media/realm_bosses.png)

*Controlled native gameplay QA captures; the attacks, health bars, phase indicators and exposure windows use the real combat state.*

## Project highlights

- Four-direction character animation, directional melee, ranged and area attacks, tactical traps, channeling, healing, mana, and invulnerable dodge.
- Three pixel-art realms, six encounters, 23 spirits and three distinct two-phase guardian encounters.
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

Godot 4.8 Stable (Windows, GL Compatibility). Automated regression suites for gameplay, VFX, class selection, trap triggers, spell channeling, healing, run blessing mechanics, and save migration passed. The build regression suite checks weighted random deals, rank caps, queueing, and all 22 upgrade mechanics. The guardian suite verifies telegraphs, active collisions, phases, recovery, projectiles, rewards and validated formations. Action-only simulated playthroughs completed all three realms, all 23 enemies, all three guardians, and both camps on each of the three classes, earning five blessing choices per run.

[Architecture and data design](docs/architecture.md)

## Release status

This is a **portfolio showcase**, not a public source-code release or downloadable playable distribution. Game source, art masters and commercial package remain private. Browser export and a commercial release are planned after validation.
