# Mini Python Game 01 — Flower Splicing & Weather Garden (Design & Architecture)

Design specification and top-down architecture planning repository for a 60 FPS Pygame project centered on growing flowers, splicing hybrid plants, and reacting to unusual weather effects.

## Files

- [`feature-specification.txt`](./feature-specification.txt) — Four-part specification covering inputs (UI events, catalogs/state, visual assets), outputs (Pygame frames, hybrid plants, inventory state), constraints (pure genetic/math helpers, decoupled rendering, asset fallbacks), and edge cases.
- [`top-down-architecture.txt`](./top-down-architecture.txt) — Level 1 (`main()` orchestrator) and Level 2 subsystem diagram covering Engine Subsystems, UI Manager, Asset Engine, and Garden State.
