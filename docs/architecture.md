# System Architecture

Dark Rite uses a modular Godot scene and editable JSON data.

    Keyboard / mouse input
              |
      Gameplay controller -> Combat and enemy state
              |                    |
      Progression / loot / shop   Skill tuning
              |                    |
      Checkpoint system      Validated JSON configuration
              |
      Presentation: art, HUD, audio, VFX

## Design decisions

- The gameplay state is separated from rendering, allowing visual assets and presentation to change independently.
- Abilities, enemies, items and encounter formations use editable data validated before loading.
- The checkpoint file is versioned and validated; malformed data is rejected.
- Enemy attacks use readable telegraphs; the logical movement plane and physical pixel rendering target are separate.
- Automated QA includes smoke tests, simulated tactical playthrough, clean import and layout capture.

## Illustrative skill configuration

Example of the data-driven approach (not the full game source):

    {
      "name": "Example skill",
      "cost": 10,
      "cooldown": 1.2,
      "range": 45,
      "damage": 20,
      "kind": "arc"
    }

Full source code and master assets remain private for future development and potential commercial release.
