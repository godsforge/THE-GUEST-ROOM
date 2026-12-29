# Phase 0: project audit

Date: 2026-12-29 (UTC)

## State found
The repository was empty: no commits, Unity project, scenes, scripts, packages or assets.
Every system in GDD section 10 is missing. There is nothing to reuse or repair.
The owner chose to start a fresh project.

The Unity version, URP, packages and Input System are unconfirmed until the project is created.

## Open decisions
| # | Decision | Needed by |
|---|---|---|
| 1 | Title: the owner gave "The Guest Room"; the GDD says "The House Has No Exit" | Phase 1 |
| 2 | Repository visibility: public when audited; private recommended | First push |
| 3 | Can Meera capture Arjun? The GDD gives her no capture distance | Phase 6 |
| 4 | Room layout: "Locked Bedroom" and "Main bedroom" do not match between map and room list; the map makes the locked bedroom the only route to the basement | Phase 7 |
| 5 | Purpose of the Chapter 4 vehicle key; the only escape route is the side gate | Phase 8 |
| 6 | Section 17 shows Arjun his photo at the start, weakening the Chapter 3 reveal | Phase 9 |
| 7 | List of "major evidence", and the ending when the player has all of it and trusts Meera | Phase 9 |
| 8 | Real-world causes for the child's voice and changing photograph | Phase 9 |

## Technical risks
- Capture (Phase 3) needs checkpoints before the save phase (12). Plan: small in-memory checkpoint in Phase 3.
- Raghav (Phase 5) needs navigation before the house exists (Phase 7). Plan: use the test scene, then retest in the house.
- The sample save data lacks player rotation, partial puzzle state, doors, enemy state and a checkpoint inventory.
- The GDD gives no player speeds. Raghav chases at 3.5 m/s, and there is no stamina.
- Unity 6.7 LTS is a very recent release; check package and asset compatibility.
