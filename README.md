# Nightfall (archived prototype): visual and technical showcase

A co-op action-RPG prototype built Nov 20 – Dec 14 2026 (≈3,100 commits) in Godot 4.7 with a Three.js/HTML predecessor.
**Status: archived, unfinished.** Systems were built without one overall vision; this page shows what worked, not a shipped game.

## What is real here
- **Painted-plate maps:** one painted image projected onto a plane at a fixed camera, with real 3D only for movers. Gate Hall and the bridge are the best examples (`screenshots/environment/`).
- **Cut-out spell VFX:** effects extracted from painted targets and animated as alpha layers.
- **Character animation pipeline:** rigged heroes with per-skill animation sheets (`screenshots/characters/`).
- **Many arenas** built on one gameplay loop (`screenshots/maps/`).
- **Tooling:** a resource-capped job runner for Blender/Godot/TripoSG on a laptop; headless bot simulation for balance.

## Honest weaknesses
- Several arena screenshots show dense debug UI and placeholder-looking floors.
- The bridge screenshot shows visible texture stretching and a hero that does not sit in the scene.
- Some models were AI-generated (TripoSG); painted concepts were AI-assisted.

## Licences
See `docs/asset_licences.md`. Third-party audio (CC0 / CC-BY) is credited there. AI-assisted art is marked as such. Review before public release.

Original project: private repository, unchanged.
