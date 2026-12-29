# The Guest Room

First-person low-poly psychological stealth horror. Windows PC, Unity 6.7 LTS (6000.7.1f1), URP, C#.

- Specification: `Documentation/THE_HOUSE_HAS_NO_EXIT_GDD_AND_CLAUDE_BUILD_PLAN.md` (the GDD uses the old title)
- Audit and open decisions: `Documentation/PROJECT_AUDIT.md`

## Rules
- Work on one GDD phase at a time, in order. Get owner approval before starting each phase.
- Do not change the Unity version.
- Get owner approval before adding, removing or updating packages, deleting or replacing existing work, importing assets, or committing, pushing or merging.
- Ask when a missing story or gameplay detail materially affects the game.
- Record third-party assets in `Documentation/ASSET_LICENSE_REGISTER.md` before import.
- Use stable IDs for items, puzzles, clues, checkpoints and story flags. Keep definitions separate from save data.
- Commit each Unity asset together with its `.meta` file.
- Say what was implemented, compiled, tested and unverified. Never claim a result that was not observed in Unity.

## Phase report
PHASE, STATUS, IMPLEMENTED, FILES CREATED, FILES MODIFIED, FILES DELETED, TESTS PERFORMED, TEST RESULTS, KNOWN ISSUES, NEXT PHASE.
Also include the build result, asset/licence changes, Git status and manual verification steps (GDD section 15).
