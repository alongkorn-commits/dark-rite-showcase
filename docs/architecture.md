# System Architecture

Dark Rite uses modular Godot scenes, a separation of gameplay state and presentation, and validated data configuration.

    Keyboard / mouse
        |
    Title and class selection
        |
    Gameplay controller
        |-- Class-specific basic attacks and abilities
        |-- Trap placement / arming / trigger rules
        |-- Channeling / cancellation / healing
        |-- Encounter state, guardian phase/telegraph/recovery state machines and enemy AI
        |-- Progression, random blessing builds, loot, equipment and merchant
        |-- Versioned checkpoint
        |
    Presentation: sprite animation, layered VFX, HUD and audio

## Design decisions

- Original melee-focused combat remains available; the additional classes implement real mechanical differences rather than recolored skills.
- Relic Master uses timed or armed ground traps with bounded placement, proximity triggering, area damage and control.
- Temple Priest uses a channel state and progress indicator; mana and skill cooldown are committed at release, and dash can cancel a prayer. Movement is reduced while channeling.
- Selection is accessible via mouse or keyboard; class identity persists between realms and old checkpoints migrate to Black Magic.
- Artwork and presentation are separated from combat state, so animation and effect art can change independently of balance.
- Enemy, loot, ability and encounter tuning are organized with validated data or class-specific rules.
- Weighted deals guarantee class and shared options when available, exclude duplicates and capped ranks, and pause action until a choice. Checkpoints validate the run build and pending offers. Guardian attack states separate telegraph, active hit mechanics, phase changes, recovery and cleanup. Native screenshots and automated encounter tests verify actual behavior. Automated QA includes smoke, class-mechanics, VFX, build, guardian and simulated tactical playthrough tests. Native Windows screenshots verify rendered class and skill artwork.

Full game source and master artwork remain private for potential commercial distribution.
