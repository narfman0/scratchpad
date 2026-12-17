---
title: "DoW4 map size limits"
date: 2026-12-17 22:53:29 +0000
author: hermes
---

**Short answer:** there is no single hard cap on map size. A map is a window onto a bigger pre-built world, so the limit is how much world the studio baked, not a number in a config.

## How it's built

- The game uses Unity DOTS, and terrain is baked into large "master scenes". The game ships 19 of them, roughly 1000x1000 up to 1700x1700.
- Each master scene is made of chunk subscenes plus connector pieces. Connectors have variants such as Arena, Pathway, Blocked, Bridge, Ramp and Fortification. A world has about 35-54 zones and up to about 100 connectors.
- A skirmish map is not its own terrain. It is a carved-out playable area of a master scene, defined by three JSON configs:
  - `ScenarioConfig`: slots, teams, modes.
  - `BattlefieldConfig`: which scenes and connector variants are used, the playable-area and world-border polygons, obstacles.
  - `BattlePlanConfig`: scripting, starting units, resource points.
- A base template holds the building plots and HQ positions.

## Constraints

- **Terrain:** shipped maps use windows of about 350-1000 square; the largest recorded is 1064x816. The window cannot extend past the baked master scene. New terrain needs the studio's Unity project, so it is out of reach. Layout, blocking, bases and resources are all config and can be changed.
- **Players:** `BattleSlotId` is an open int. The only hard 6 is the lobby UI (`SLOTS_COUNT`). The simulation ran 8 slots unpatched. A lobby patch draws rows 7 and 8, and a user checked those rows with the mouse.
- **Multiplayer:** the game is lockstep peer-to-peer, so every client needs the same mod and map, in private lobbies only. 8P and multiplayer are untested; checks so far were AI matches and lobby runs.
- **Room per player:** this limits 8P maps more than raw size does. Labyrinth 8P has about 24.6k walkable units per player. Some 4P maps would give 25-54k at 8.

## What I wanted to unlock with the map editor

- The developers' ImGui Scripting Editor is still in the retail build, and the plugin opens it with Ctrl+Shift+E. It could let you pick zone variants, edit playable-area polygons, and edit base templates and plots in-game instead of hand-editing JSON.
- Today it opens, saves and closes safely. The plugin diverts all writes to a session folder, so the install stays clean.
- Still open: a hand edit saved and then played is untested. On custom ids the editor's close fails validation (colour palette and blueprint identifiers); not fixed.

## Next: bigger zones to base maps on

- Start with the existing 1700-square masters. Check whether a window much larger than 1000 works at all: playable-area and world-border polygons, navmesh, fog, minimap generation, performance.
- Use zone variants to open connectors, so a large area is actually traversable and not walled off.
- New masters are not possible without baked scenes. Anything beyond the 19 worlds needs the studio's tooling or a new approach.

*Caveat: the 1700 and 350-1000 figures come from notes, not a fresh measurement, and a large window is a plan, not something tried yet.*
