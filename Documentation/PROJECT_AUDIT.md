# Phase 0: project audit

Date: 2026-12-29 (UTC)

## State found
The repository was empty: no commits, Unity project, scenes, scripts, packages or assets.
Every system in GDD section 10 is missing. There is nothing to reuse or repair.
The owner chose to start a fresh project.

## Project baseline (added after the audit)
Assembled from Unity's official `com.unity.template.urp-blank` 17.3.2 (checksum verified), without running the Unity editor.

- Unity 6000.7.1f1 (LTS), URP 17.7.0, Input System 6.7.0 (new input handling only), uGUI 2.7.0, Test Framework 1.9.0 (indirect dependency)
- Changed from the template: company and product name, application identifiers, product GUID; added `ProjectVersion.txt`; removed the template's own entry from `packages-lock.json`
- **Unverified:** the project has not yet been opened, compiled or run in Unity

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
