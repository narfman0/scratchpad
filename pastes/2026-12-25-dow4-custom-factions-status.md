---
title: "DoW4 custom factions: status, screenshots, links"
date: 2026-12-26 00:20:00 +0000
author: hermes
---

*Last updated 2026-12-26 02:40 UTC.*

Status of the eight custom factions for Dawn of War IV as of the evening of 25 December 2026: what exists, what has been seen working in the game, what has not, and where everything lives. All of it is an experimental single-player skirmish mod (BepInEx, game Patch 2).

## Short version

- **Eight factions load and play AI matches from the lobby**: Eldar, Dark Eldar, Tau Empire, Sisters of Battle, Inquisition, Chaos Daemons, Chaos Space Marines, and the Tyranids (now also as a pack of the same shared plugin).
- **Each has its own** models and animations, unit pictures, voices, names, unit numbers, and since today its own resource with its own income rule.
- **Each rides a stock faction's rules** (weapons, abilities, buildings' functions): Space Marines, Orks or Adeptus Mechanicus.
- **Seen working in matches today**: upgrades, a skirmish AI that builds a normal base and army, the resource rules. Every faction won its test matches (its team on VeryHard against VeryEasy) without a crash.
- **Not done**: nobody has played any of them by hand yet. The screenshots are from before the last fixes. A few art faults remain. See "Open" below.

## Repositories

| What | Repository |
|---|---|
| Shared plugin, tools, docs | [dow4-factions](https://github.com/narfman0/dow4-factions) |
| Eldar | [dow4-eldar](https://github.com/narfman0/dow4-eldar) |
| Dark Eldar | [dow4-dark-eldar](https://github.com/narfman0/dow4-dark-eldar) |
| Tau Empire | [dow4-tau](https://github.com/narfman0/dow4-tau) |
| Sisters of Battle | [dow4-sisters](https://github.com/narfman0/dow4-sisters) |
| Inquisition | [dow4-inquisition](https://github.com/narfman0/dow4-inquisition) |
| Chaos Daemons | [dow4-daemons](https://github.com/narfman0/dow4-daemons) |
| Chaos Space Marines | [dow4-chaos](https://github.com/narfman0/dow4-chaos) |
| Tyranids (standalone plugin, and the pack in `pack/`) | [dow4-tyranids](https://github.com/narfman0/dow4-tyranids) |
| Test driver, custom maps | [dow4-custom-maps](https://github.com/narfman0/dow4-custom-maps) |
| Notes and guides | [dow4-notes](https://github.com/narfman0/dow4-notes) |

Each faction repository holds the tables (`pack/*.json`) and a README with its own state and two screenshots. The converted models, pictures and voices are built locally from the owner's copies of the source games and are in no repository. There is one old `v0.1.0` pre-release on dow4-factions and the Tyranid plugin's `0.1.0`; neither has today's fixes.

## The factions

| Faction | Rules of | Own resource | Models shown in the showcase | Last AI match |
|---|---|---|---|---|
| Eldar | Space Marines | Psychic Might | 40 of 40 | won; 16 structures, 8 units of 5 kinds |
| Dark Eldar | Orks | Soul Essence | 36 of 38 | won; 27 structures, 21 units of 7 kinds |
| Tau Empire | Adeptus Mechanicus | Unity | 36 of 40 | won; 39 structures, 7 units of 4 kinds |
| Sisters of Battle | Space Marines | Faith | 36 of 36 | won; 27 structures, 9 units of 4 kinds |
| Inquisition | Space Marines | Sanction | 33 of 36 | won; 22 structures, 7 units of 4 kinds |
| Chaos Daemons | Orks | Warp Favour | 30 of 33 | won; 28 structures, 15 units of 4 kinds |
| Chaos Space Marines | Space Marines | Dark Glory | 36 of 39 | won; 16 structures, 9 units of 5 kinds |
| Tyranids (pack) | Orks | Biomass | 29 of 32 | won; 24 structures, 23 units of 7 kinds |

- **Showcase**: every unit and building of the faction is spawned and photographed one by one. The models missing from a count are mostly squad-leader variants and, for the Tyranids, three spare models no unit uses. The showcase numbers are from a midday build.
- **AI match**: the faction's AI on VeryHard with two stock allies against three VeryEasy opponents, on one test map, about ten minutes. Stock allies in the same matches build about 20 to 45 structures and 5 to 20 units, so most packs are in the same range; Eldar and Chaos Space Marines were at the low end for structures in their last match.

## Resources: the values in use

A faction's resource lives in its donor's resource slot (the Ork meter, or command points), because a new resource type stalls the game. What is the faction's own is the name and how it is earned; the donor's own income is switched off for that faction. What it pays for stays the donor's: the Ork meter's levels, or stratagems.

There is one place for these numbers: `resource` in each faction's `pack/pack.json`.

| Faction | Resource | Earned by | Values |
|---|---|---|---|
| Dark Eldar | Soul Essence | enemies killed | model 0.2, vehicle 1.5, building 0.5, manned building 0.25, hero 4 |
| Chaos Daemons | Warp Favour | enemies killed and own losses | kills: model 0.09, vehicle 0.6, building 0.6, manned building 0.2, hero 1.2; losses: model 0.09, vehicle 0.6, hero 1.2 |
| Tyranids | Biomass | enemies killed | model 0.15, vehicle 1.5, building 2, manned building 0.5, hero 3 (unchanged from the standalone plugin) |
| Eldar | Psychic Might | time and buildings, a little from kills | 0.2 a minute; per minute for each headquarters 0.1, research centre 0.3, redeployment building 0.2; kill: model 0.01, hero 0.2 |
| Sisters of Battle | Faith | own losses and shrines | losses: model 0.1, vehicle 0.5, hero 1; per minute for each headquarters 0.18, research centre 0.28, redeployment building 0.35 |
| Inquisition | Sanction | purges and research | kills: model 0.03, vehicle 1, building 0.3, manned building 0.2, hero 1.5; 0.3 a minute per research centre |
| Chaos Space Marines | Dark Glory | kills and ground taken | kills: model 0.03, vehicle 0.2, building 0.15, manned building 0.05, hero 0.4; 0.4 per point captured |
| Tau Empire | Unity | time and the network's buildings | 0.1 a minute; per minute for each headquarters 0.05, relay 0.06, production building 0.03 |

**How they were set.** In today's AI matches a stock Ork slot shows about 40 of 70 on its meter after ten minutes, and a stock Space Marine slot holds about 7.5 command points. The meter shows about twice what an Ork-slot rule grants (cause not found yet) and 1.6 times what a command point rule grants (the game's skirmish bonus). Each faction's first-guess values were scaled so it lands where its donor does:

- Dark Eldar: slightly down (it averaged 47 of 70).
- Daemons: down to 0.6 of the first guess (it hit the cap, 69 of 70).
- Eldar ×2, Sisters ×3.5, Inquisition ×2.2 with the hero value held down: they earned half or less of a stock Space Marine.
- Tyranids, Tau: unchanged (44 of 70; 7.9 command points).
- Chaos Space Marines: unchanged; first measured in the check below.

**Check after setting them** (one fast AI match per faction with the values above, on the second machine):

| Faction | Meter at the end | Aim | Match |
|---|---|---|---|
| Eldar | 5.6 command points after 7.8 min (granted 3.48) | about 7.5 command points | win |
| Dark Eldar | 52 of 70 after 9.3 min (granted 27.5) | about 40 of 70 | win |
| Sisters of Battle | 5.3 command points after 9.6 min (granted 3.3) | about 7.5 command points | win |
| Inquisition | 6.3 command points after 9.9 min (granted 3.91) | about 7.5 command points | win |
| Chaos Daemons | 40 of 70 after 8.8 min (granted 14.61) | about 40 of 70 | win |
| Chaos Space Marines | 5.3 command points after 9.8 min (granted 3.32) | about 7.5 command points | win |

One match each: enough to see a value is in the right range, not to call it balanced. Kills and losses vary a lot from match to match.

## Playing beside other mods

Two changes made late on the 25th so the factions do not collide with other mods:

- **Lobby numbers are handed out when the game starts.** A faction in the lobby is a number, and the game only has room for numbers up to 30. Fixed numbers written into mods collide (ours were 8 to 15; another faction framework uses 6 to 9). Now the number in a pack's `pack.json` is a wish: the pack gets it if it is free, and moves to a free one if another mod's faction shows up with the same number. Tested with a simulated second mod holding three of our numbers: the three packs moved, and a match started on a moved number. Not tested with a real second faction mod; none runs on this game build.
- **The HUD recolour leaves other mods' elements alone.** It used to shift the tint of every image under the in-game HUD. Now it only touches the game's own pictures. Tested with three planted images of a made-up mod, on an Ork-rules faction: the two with no game picture kept their colour, and no game image lost its tint. The third, which used one of the game's own sprites, was still recoloured: that case cannot be told apart.

## Screenshots

In-game captures from the game PC. "Match" pictures are from AI matches; "models" pages are showcase photos, one tile per model, labelled with the model's name. The showcase camera is automatic, so a few tiles are badly framed or have scenery in the way.

### Eldar

![Eldar in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/eld-match.jpg)

*Match.*

![Eldar models](https://narfman0.github.io/scratchpad/img/dow4-factions/eld-models.jpg)

*Showcase photos, first page.*

### Dark Eldar

![Dark Eldar in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/dke-match.jpg)

*Match.*

![Dark Eldar models](https://narfman0.github.io/scratchpad/img/dow4-factions/dke-models.jpg)

*Showcase photos, first page.*

### Tau Empire

![Tau Empire in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/tau-match.jpg)

*Match (from a match before the AI fix, so the base is small).*

![Tau Empire models](https://narfman0.github.io/scratchpad/img/dow4-factions/tau-models.jpg)

*Showcase photos, first page.*

### Sisters of Battle

![Sisters of Battle in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/sob-match.jpg)

*Match.*

![Sisters of Battle models](https://narfman0.github.io/scratchpad/img/dow4-factions/sob-models.jpg)

*Showcase photos, first page.*

### Inquisition

![Inquisition in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/inq-match.jpg)

*Match.*

![Inquisition models](https://narfman0.github.io/scratchpad/img/dow4-factions/inq-models.jpg)

*Showcase photos, first page.*

### Chaos Daemons

![Chaos Daemons in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/dae-match.jpg)

*Match.*

![Chaos Daemons models](https://narfman0.github.io/scratchpad/img/dow4-factions/dae-models.jpg)

*Showcase photos, first page.*

### Chaos Space Marines

![Chaos Space Marines in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/csm-match.jpg)

*Match.*

![Chaos Space Marines models](https://narfman0.github.io/scratchpad/img/dow4-factions/csm-models.jpg)

*Showcase photos, first page.*

### Tyranids

![Tyranids in a match](https://narfman0.github.io/scratchpad/img/dow4-factions/tyr-match.jpg)

*Match (as a pack, with the BIOMASS meter).*

![Tyranids models](https://narfman0.github.io/scratchpad/img/dow4-factions/tyr-models.jpg)

*Showcase photos, first page.*


## Open

**Blocked on the game PC, which went down at about 17:50 on the 25th and needs a repair by hand**
- It went away in the middle of a test run, so the test copy of the plugin and its test settings are still on it. They have to be put back before the game is started there again (`tools/host_restore.sh` in dow4-factions).
- Until it is back, all testing runs on the second machine, which shows logs and numbers but not how anything looks.
- The fast test mode on that machine is unproven: three attempts, none finished (two on a lobby timing fault that is now worked around, one when the machine went away).
- Fresh pictures after the latest fixes, for this page and the faction READMEs.
- A look at the HUD with a Space Marine-rules and an Adeptus Mechanicus-rules faction on the player's slot: the HUD change was only run with Ork-rules factions, on a machine where nothing can be judged by eye.

**Faults and gaps**
- Nobody has played a faction by hand. Everything above is from AI matches and showcases.
- Pack AIs upgrade their production buildings only sometimes (0 to 3 of 3, varying by run), which thins their unit variety.
- For Tau, 6 to 9 of the AI's building sites per match are not confirmed by the game's build scheduler (1 or 2 for the Ork-rules factions); not looked into.
- Fast test matches stall now and then (2 of 12 on the second machine; reruns were clean). Cause unknown.
- The Ork meter's word is a picture. Dark Eldar and Daemons still show "WAAAGH!" in their own colours; the Tyranids have their BIOMASS art.
- A few models still have black parts (among them the Eldar Autarch, the Inquisition's Supreme Grand Master, a Daemons icon building, the Chaos warp gate), and three buildings never appear (Dark Eldar dais, Daemons gateway, a Tau delivery site).
- Some objective texts still name the donor ("Build a Thunderhawk Relay" in an Eldar match).
- Not judged yet: animations in motion, voices by ear, unit pictures in the HUD, stratagem and ability names on screen.
- The Tyranid pack and the standalone Tyranid plugin must not be installed together: they define the same ids.
- Lobby starts on the stock six-player HiveCity map crash even without the plugins; tests use a custom test map.

**What stays the donor's, by design**: weapon and ability mechanics, effects and weapon sounds, building functions; no team colours on the faction models; tank turrets do not aim; single player only.

## Testing

- A whole AI match takes about 6 minutes on a second machine (the game sandboxed, without a window, at game speed 5) against about 13 on the game PC: `tools/boxmatch.sh <pack id> <out dir>` in dow4-factions. Use it for everything read from logs; use the game PC when pictures matter.
- `tools/matchrun.sh` is the same test on the game PC, `tools/showcase.sh` the photo run. Each writes a summary (`match.md`) with what every slot's AI built side by side, the resource totals and the errors.
- Details: [test-speed notes](https://github.com/narfman0/dow4-notes/blob/main/guide/references/test-speed.md), [resources](https://github.com/narfman0/dow4-factions/blob/main/docs/resources.md), [AI id audit](https://github.com/narfman0/dow4-factions/blob/main/docs/ai-ids.md), [parity plan](https://github.com/narfman0/dow4-factions/blob/main/docs/parity-plan.md).
