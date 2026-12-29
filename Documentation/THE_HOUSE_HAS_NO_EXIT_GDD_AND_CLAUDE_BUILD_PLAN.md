# THE HOUSE HAS NO EXIT
## Complete Game Design Document and Claude Build Plan
Version 1.0 | Windows PC | Unity 6.7 LTS | URP | C# | First-person low-poly psychological stealth horror

## How to use this document

Give this document to Claude together with access to the Unity project repository.

Claude must work **one phase at a time**. It must not begin the next phase until the owner explicitly approves the current phase.

### Required first response from Claude
Before modifying anything:
1. Inspect the repository and Unity project.
2. Read `CLAUDE.md` and all relevant project documentation.
3. Confirm the exact Unity version, render pipeline, input system, packages and project structure.
4. Identify existing systems that can be reused.
5. Report current state, missing systems, risks and conflicts with this GDD.
6. Propose Phase 1 only.
7. Make no code, scene, asset, package, project-setting or Git changes until approved.

### Non-negotiable rules
- Do not change the Unity version.
- Do not add, remove or upgrade packages without approval.
- Do not replace working systems without a clear reason and approval.
- Do not rewrite the whole project.
- Do not claim tests, builds, imports or integrations succeeded unless actually verified.
- Do not commit, push, merge or delete branches without approval.
- Preserve existing project conventions where practical.
- Use stable IDs for items, puzzles, clues, checkpoints and story flags.
- Keep content definitions separate from runtime save data.
- Report blockers honestly.
- Ask before irreversible or ambiguous changes.
- Do not assume a Sketchfab model is free for commercial use.

---

# 1. Game overview

**High concept:** A 17-year-old schoolboy named Arjun wakes up locked inside an ordinary-looking family house. Two kidnappers are keeping him there. He must explore the property, avoid being caught, solve environmental puzzles, uncover why he was kidnapped and escape.

| Category | Decision |
|---|---|
| Genre | First-person stealth / psychological escape horror |
| Platform | Windows PC |
| Engine | Unity 6.7 LTS |
| Rendering | URP |
| Language | C# |
| Visual style | Low-poly, PS1-inspired |
| Camera | First-person only |
| Players | Single-player |
| Combat | None |
| Main location | One suburban house and its property |
| Main characters | Arjun, Raghav, Meera |
| Chapters | 5 |
| Major puzzles | 8–12 |
| Endings | 3 |
| Target playtime | 2–4 hours |
| Capture | Short cinematic, then checkpoint restart |

## Design pillars
1. Tension through stealth, not combat.
2. Believable domestic horror: the house looks normal at first.
3. Two distinct antagonists with different behaviours.
4. Puzzles support exploration, story or escape progression.
5. Enemy detection is fair and understandable.
6. Compact, dense level design; every room has a purpose.
7. Story is revealed through environmental evidence.

# 2. Story bible

## Premise
Arjun disappears while returning home one evening. He wakes in an unfamiliar bedroom. The door is locked from outside and his phone is missing.

Raghav and Meera, a couple who appear to be an ordinary family, are keeping him there. They provide food and speak politely but refuse to let him leave.

Arjun searches for an escape route and discovers missing-person reports, recordings, photographs and notes. One photograph shows Arjun years before the kidnapping.

**Central mystery:** Why did this couple have information about Arjun long before they abducted him?

## Narrative truth
Keep the story grounded in psychological horror. Do not use a supernatural explanation as a shortcut.

- Meera lost her young son several years ago.
- Raghav became obsessed with restoring the family life they lost.
- They began collecting information about vulnerable children and families.
- Arjun's childhood is connected to the original tragedy through an event his family never fully explained.
- The kidnappers convinced themselves that keeping Arjun is justified.
- Arjun is not literally their missing son. He is a separate person being manipulated into filling an emotional role that was never his.

Reveal this gradually through evidence, not one exposition dump.

## Arjun — protagonist
- Age 17; schoolboy.
- Observant, nervous and resourceful.
- Wears school trousers, casual shirt and worn shoes.
- Survives through observation and improvisation, not fighting.
- Breathes heavily under stress and makes short internal observations at key discoveries.

## Raghav — primary antagonist
- Controlling, aggressive and suspicious.
- Patrols the house and exterior.
- Checks doors and investigates noise.
- Reacts quickly to escape attempts.
- Searches likely hiding places when there is evidence.
- Must not magically know the player's location.

## Meera — secondary antagonist
- Calm, emotionally unstable and manipulative.
- Spends time in the kitchen and living room.
- Brings food and sometimes leaves useful objects accessible.
- May mislead the player or investigate disturbances.
- Creates uncertainty: is she helping, manipulating or protecting her distorted idea of family?

## Character contrast

| Situation | Raghav | Meera |
|---|---|---|
| Player makes noise | Aggressively investigates | Cautiously investigates |
| Player is discovered | Pursues | Calls Raghav or blocks a route |
| Player finds documents | Tries to conceal evidence | May leave clues accessible |
| Final chapter | Attempts to stop escape | Makes a final choice |

Use documents, photographs, missing-person reports, handwritten notes, audio recordings, short dialogue and scripted environmental changes. Avoid long unskippable exposition.

# 3. World and level design

## Property layout

Build a compact, interconnected house. This is a gameplay connectivity diagram, not a final architectural blueprint.

```text
                         FRONT YARD
                             |
                        FRONT DOOR
                             |
                         LIVING ROOM
                         /         \
                   KITCHEN       HALLWAY
                     |           /   |   \
                  DINING     BEDROOM BATHROOM
                                |
                         LOCKED BEDROOM
                                |
                         BACK HALLWAY
                                |
                           BASEMENT
                                |
                         STORAGE AREA
                                |
                           BACK DOOR
                                |
                          BACKYARD
                         /        \
                     SHED       SIDE GATE
                                  |
                                 ROAD
```

| Room | Purpose |
|---|---|
| Arjun's bedroom | Tutorial and initial escape |
| Living room | Patrol, photographs, observation |
| Kitchen | Item collection and sound stealth |
| Dining room | Story clues and dialogue |
| Main bedroom | Documents and keys |
| Bathroom | Small puzzle and hiding opportunity |
| Basement | Main story revelation |
| Storage area | Tools and escape equipment |
| Backyard | Outdoor stealth |
| Shed | Final puzzle resources |
| Side gate | Final escape route |

**Art rule:** Do not make every room dark, dirty or full of horror props. The contrast between normal domestic surroundings and disturbing discoveries is the point.

## Chapter 1 — The Bedroom (15–25 min)
Objective: Escape the locked bedroom.
1. Arjun wakes up.
2. Learn movement and camera controls.
3. Inspect the bedroom.
4. Find a small object to open a drawer.
5. Find a key inside the drawer.
6. Open the bedroom door.
7. Hear Raghav approaching.
8. Learn to hide.
9. Reach the corridor.

Puzzle: A screwdriver is hidden in a school bag. It opens a loose panel under the desk. The panel contains the drawer key.

First capture: Raghav hears a dropped object and enters. The player hides under the bed. If discovered, play the capture cinematic and restart at the bedroom checkpoint.

## Chapter 2 — The House (25–40 min)
Objective: Find a way out of the main house.
- Learn both kidnappers' patrol routines.
- Search the living room for a spare key.
- Find a clue about the basement.
- Access the main bedroom.
- Discover the front door has multiple security barriers.

Puzzle: A family photograph contains a date and partially obscured address. Match the date with a calendar in the living room. The date gives the combination to a lockbox.

Puzzle: A corridor door uses an electrical lock. Find a fuse in a storage cupboard, read a maintenance note and restore the correct circuit.

Story clue: Discover a missing-person newspaper clipping connected to Meera.

## Chapter 3 — The Basement (25–40 min)
Objective: Discover why Arjun was kidnapped.
- Find basement key.
- Restore limited lighting.
- Search storage containers.
- Find old recordings.
- Access locked records cabinet.
- Discover connection between kidnappers and missing children.

Generator puzzle: Find fuel, locate generator control, read handwritten instructions and activate the correct switch sequence. The generator creates noise and can attract Raghav.

Recording puzzle: Match three tape labels to dates using basement documents to unlock a cabinet.

Major revelation: Find an old photograph of Arjun, a missing-person report, handwritten notes and a recording about the family's missing son. Arjun realises the kidnapping was planned long before he disappeared.

## Chapter 4 — The Backyard (20–35 min)
Objective: Find a route outside the property.
- Reach backyard.
- Search shed.
- Avoid Raghav's exterior patrol.
- Find a way to open side gate.
- Locate a vehicle key or alternative escape mechanism.

Shed puzzle: The combination is distributed across a garden maintenance note, calendar and number painted on a toolbox.

Gate puzzle: Find a missing handle and tool to repair the manual latch.

## Chapter 5 — The Final Escape (20–35 min)
Objective: Escape the property.
1. Arjun prepares to leave.
2. Meera confronts him.
3. Player makes a dialogue decision.
4. Raghav discovers the escape attempt.
5. Player navigates a final pursuit.
6. Player reaches the gate.
7. Ending depends on evidence and earlier decisions.

### Endings
- **Escape:** Complete the main route without enough evidence. Arjun reaches the road and finds help, but the larger history remains concealed.
- **The Truth:** Discover all major evidence. Arjun escapes with proof and exposes the kidnappers' activities.
- **False Freedom:** Trust Meera without investigating fully. She assists with an escape route, but the final scene suggests she manipulated Arjun into protecting her.

Endings must change the final sequence and story outcome, not just display different text.

# 4. Player and gameplay systems

## Movement
Actions: walk, sprint, crouch, look, interact, inspect, hide and pause.

Default controls:

| Input | Action |
|---|---|
| WASD | Movement |
| Mouse | Look |
| Shift | Sprint |
| Ctrl | Crouch |
| E | Interact |
| Tab | Inventory |
| Esc | Pause |
| Left mouse | Use selected item |
| Right mouse | Inspect item |

Requirements:
- Smooth first-person camera.
- Configurable sensitivity.
- Collision-safe camera.
- Crouch height and movement speed configurable.
- Sprint increases noise.
- Crouching reduces noise and exposure.
- Do not add stamina unless it clearly improves the game.
- Controls must be remappable before release.

## Interaction
Use camera raycast or the existing project interaction framework. Interactables support prompt text, range, optional line-of-sight, interaction state, feedback sound and stable ID. Avoid one giant interaction script.

## Inventory
Starting capacity: four carried item slots.

Categories: keys, tools, puzzle objects and consumables. Story documents go into a journal and do not consume slots.

Required: pickup, inspect, select, use on target, consume/remove where appropriate, stable IDs, no duplicate pickups.

## Hiding
Initial locations: under beds, wardrobes, behind curtains, large storage spaces and suitable furniture.

Each hiding spot needs stable ID, entry/exit positions, camera pose, player visibility rules, enemy inspection rules, audio behaviour and occupied state.

Hiding is not guaranteed safety. Enemies inspect places only when they have a believable reason. Do not inspect every hiding spot on every patrol.

## Noise
Noise sources: sprinting, loud floor surfaces, dropped objects, creaky doors, machinery and optional breakable/movable objects.

A noise event contains position, loudness/radius, type, lifetime and optional source ID. Enemies investigate the event location, not magically know the player's exact position.

## Capture
1. Disable player input.
2. Trigger a short capture animation/cinematic.
3. Fade to black.
4. Load latest checkpoint.
5. Restore checkpoint inventory and puzzle state.
6. Reset temporary noise and suspicion.
7. Restore enemies to checkpoint-defined states.
8. Re-enable player input.

Target cinematic: 2–4 seconds. Avoid graphic violence.

# 5. Enemy AI

## State machine

```text
PATROL
  | sound or visual clue
  v
SUSPICIOUS
  | confirm source
  v
INVESTIGATE
  | evidence found
  v
SEARCH
  | player spotted
  v
CHASE
  | player caught
  v
CAPTURE -> CHECKPOINT RESTART

If no evidence: return to PATROL.
If player escapes line of sight during CHASE: transition to SEARCH.
If search timer expires: return to PATROL.
```

## Vision
- Configurable view angle and range.
- Raycast line-of-sight.
- Walls and solid obstacles block vision.
- Distance affects detection time.
- Detection accumulates rather than instantly triggering at the edge of vision.
- Crouching and darkness may affect visibility, but do not make the player invisible.

## Hearing
- Noise events have position and strength.
- Enemies investigate noise source.
- Sprinting is louder than walking; crouching is quieter.
- Dropped objects create temporary noise.
- Doors and machinery create noise.
- No arbitrary detection through solid geometry.

## Suspicion
- Opened doors or moved objects may create suspicion.
- Enemies investigate disturbed rooms when appropriate.
- Suspicion decays gradually without new evidence.
- Communicate suspicion through behaviour, not a HUD meter.

## Raghav initial tuning

| Parameter | Starting value |
|---|---:|
| Patrol speed | 1.5 m/s |
| Investigate speed | 2.0 m/s |
| Chase speed | 3.5 m/s |
| Vision range | 10 m |
| View angle | 90° |
| Search duration | 12 s |
| Capture distance | 1.2 m |

## Meera initial tuning

| Parameter | Starting value |
|---|---:|
| Patrol speed | 1.2 m/s |
| Investigate speed | 1.6 m/s |
| Chase speed | 2.8 m/s |
| Vision range | 7 m |
| View angle | 80° |
| Search duration | 8 s |

These are prototype starting points, not final balance values.

## Patrol design
Use authored routes with a small number of contextual variations. Avoid fully random wandering. Test doors, stairs, narrow corridors and blocked paths. Enemies must not permanently block progression.

# 6. Puzzle framework

Target 8–12 major puzzles plus smaller interactions.

| Puzzle | Location | Mechanic |
|---|---|---|
| Locked drawer | Bedroom | Find tool and key |
| Photograph clue | Living room | Match dates |
| Electrical panel | Hallway | Restore correct circuit |
| Basement generator | Basement | Fuel and switch sequence |
| Recording cabinet | Basement | Match labels and dates |
| Shed lock | Backyard | Combine environmental clues |
| Gate mechanism | Backyard | Find missing parts |
| Final escape | Property | Apply collected knowledge |

Rules:
- Every solution has discoverable clues.
- Avoid arbitrary codes.
- Essential objects must be visually readable.
- No pixel-perfect interaction.
- Essential objects cannot become permanently inaccessible.
- Checkpoint reload restores puzzle state consistently.
- Add optional hints only if playtesting shows they are needed.

# 7. UI and UX

## Main menu
New Game, Continue, Settings, Credits, Exit. Background: exterior view of house with subtle rain, moving curtains or distant lights.

## HUD
Minimal interaction prompt, current objective, small contextual inventory display, subtitles and subtle audio/visual danger cues.

Do not add health bar, enemy detection meter, large minimap, constant objective arrows or excessive tutorial messages.

## Inventory
Show item icon, name, short description, selected highlight, inspect and use actions.

## Journal
Store documents, photographs, recordings and clue summaries. Do not reveal puzzle solutions automatically.

## Settings
- Graphics: resolution, quality, fullscreen.
- Display: VSync, frame-rate limit.
- Audio: master, music, ambience, effects.
- Controls: rebind keys, sensitivity.
- Accessibility: subtitles, subtitle size, brightness.
- Gameplay: toggle/hold crouch, camera shake.
- Language: English initially; architecture should support localisation.

# 8. Audio and psychological horror

| Sound | Purpose |
|---|---|
| Footsteps | Identify enemy location |
| Door creak | Warn of nearby movement |
| Distant conversation | Suggest enemy location |
| Object impact | Create noise event |
| Electrical hum | Indicate powered systems |
| Breathing | Communicate stress |
| Sudden silence | Build suspense |

Scripted events:
1. Family photograph changes between visits.
2. Child's voice comes from an empty bedroom.
3. A door is open despite being closed earlier.
4. Radio plays an old family recording.
5. Meera calls Arjun by an unfamiliar name.
6. Familiar childhood object appears in basement.

Each event must reveal information, change interpretation or support a scare. Avoid constant fake-outs.

# 9. Art direction and Sketchfab pipeline

## Visual direction
Intentional low-poly / PS1-inspired art:
- Low-poly geometry.
- Deliberately limited texture detail.
- Restrained texture filtering.
- Strong silhouettes.
- Dark interiors and selective lighting.
- Fog outside.
- Believable suburban house.
- Domestic props with story relevance.
- Subtle environmental changes.

## Asset categories
House exterior; modular walls/floors; doors/windows/curtains; beds/wardrobes/desks/chairs; kitchen cabinets/appliances; dining furniture; bathroom fixtures; basement shelves/boxes; generator; shed/garden props; gate/fence; school bag/notebooks; keys/screwdriver/fuse/fuel can; photos/documents/tapes/recorder; Arjun, Raghav and Meera models; character animations.

## Sketchfab connection and licensing — mandatory
The owner intends to connect a Sketchfab account or provide model IDs so Claude can find and import models.

**A Sketchfab model ID does not automatically grant permission to use a model. “Free to download” does not mean unrestricted commercial use.**

Claude must:
1. Use only a connected Sketchfab integration or explicitly authorised workflow.
2. Search for assets by category and visual fit.
3. Record exact model URL and model ID.
4. Inspect the actual licence and usage conditions.
5. Verify commercial use, modification and redistribution conditions.
6. Record attribution requirements.
7. Record author, title, URL, licence name, licence URL and access date.
8. Prefer CC0 or another licence that clearly permits the intended commercial use and modification.
9. Never bypass download restrictions, authentication, rate limits or access controls.
10. Never assume an asset is licensed because it is visible or downloadable.
11. Ask the owner about unclear, restrictive or incompatible licences.

For CC BY assets, retain required attribution in credits and a bundled third-party asset notices file. Do not treat CC BY-NC assets as suitable for commercial release. Check exact licence version. If the Sketchfab connector is unavailable, report this and ask the owner to provide authorised downloads or connect a supported integration. Never pretend a model was imported.

Maintain `Documentation/ASSET_LICENSE_REGISTER.md`:

| Asset | Model ID | Author | URL | Licence | Commercial use? | Modification? | Attribution? | Imported? |
|---|---|---|---|---|---|---|---|---|
| Example prop | Pending | Pending | Pending | Unverified | Unverified | Unverified | Unverified | No |

## Import checks
For each model: verify scale/orientation, mesh complexity, material count, texture dimensions/formats, rig/animation, missing textures/shaders, collision, polygon count, LOD needs and URP compatibility. Remove demo/unused files only after confirming they are unnecessary. Preserve licence information. Do not overwrite project assets without approval.

Do not bulk-import assets before the asset register is approved.

# 10. Technical architecture

## System diagram

```text
Game Manager
├── Player Manager
│   ├── Movement Controller
│   ├── Interaction Controller
│   ├── Hiding Controller
│   └── Noise System
├── AI Manager
│   ├── Raghav AI
│   ├── Meera AI
│   ├── Detection System
│   └── Patrol System
├── Inventory Manager
├── Objective Manager
├── Puzzle Manager
├── Narrative Manager
├── Checkpoint Manager
├── Save Manager
└── UI Manager
```

## Script responsibilities

| System | Responsibility |
|---|---|
| GameManager | Game state and scene flow |
| PlayerController | Movement and camera |
| InteractionController | Object interaction |
| InventoryManager | Item collection/use |
| HidingController | Enter/exit hiding |
| NoiseManager | Generate/distribute noise |
| EnemyController | State transitions |
| EnemyPerception | Vision/hearing |
| PatrolController | Route movement |
| PuzzleManager | Puzzle state/validation |
| ObjectiveManager | Objective progression |
| NarrativeManager | Story flags/events |
| CheckpointManager | Checkpoint restoration |
| SaveManager | Persistent storage |
| UIManager | Menus/HUD |

Use ScriptableObjects for reusable item, dialogue, puzzle and enemy definitions. Keep runtime save data separate from asset definitions.

## Suggested folder structure

```text
Assets/
└── _Project/
    ├── Art/{Characters,Environment,Props,Materials,Textures}
    ├── Audio/{Ambience,SFX,Dialogue,Music}
    ├── Prefabs/{Player,Enemies,Interactables,Items,HidingSpots}
    ├── Scenes/{MainMenu.unity,House.unity,TestEnvironment.unity}
    ├── Scripts/{Core,Player,AI,Interaction,Inventory,Puzzles,Objectives,Narrative,Save,UI}
    ├── ScriptableObjects/{Items,Dialogues,Objectives,AI}
    └── Tests/{EditMode,PlayMode}
```

This is a suggestion. Adapt to the existing project rather than moving everything blindly.

## Save data example

```csharp
[System.Serializable]
public class GameSaveData
{
    public int saveVersion;
    public int chapterIndex;
    public string checkpointId;

    public float playerPositionX;
    public float playerPositionY;
    public float playerPositionZ;

    public List<string> collectedItemIds;
    public List<string> completedPuzzleIds;
    public List<string> discoveredClueIds;

    public bool basementUnlocked;
    public bool backyardUnlocked;

    public List<string> storyFlags;
}
```

Use stable IDs. Do not rely on scene object names or array ordering as persistent identity.

Save requirements:
- Versioned save format.
- Validation on load.
- Backup file.
- Graceful corrupted-save handling.
- No duplicate item collection.
- Checkpoint inventory snapshot.
- Deterministic checkpoint restoration.
- Save/load and migration tests.

# 11. Performance targets

Initial targets:
- Aim for 60 FPS on agreed minimum PC specification.
- Baked lighting where practical.
- Limited real-time shadows.
- Occlusion culling for enclosed areas where beneficial.
- LODs for exterior assets where useful.
- Audio attenuation and controlled audio sources.
- Avoid unnecessary always-running AI calculations.

Do not claim minimum specifications until tested on representative hardware.

# 12. Phase-wise implementation plan

**One phase at a time. End every phase with a report and wait for owner approval.**

## Phase 0 — Repository audit and baseline
No implementation changes.
- Read repository instructions and documentation.
- Inspect Unity project and scenes.
- Confirm Unity version and URP.
- Inspect packages and Input System.
- Inspect player, camera, interaction and save systems.
- Inspect assets and existing licences.
- Identify broken references, missing scripts and console errors.
- Map project state against this GDD.

Deliverable: `Documentation/PROJECT_AUDIT.md`, feature inventory, missing systems, risks and Phase 1 plan.

Acceptance: no files, packages, project settings or Git state changed. Owner approves Phase 1.

## Phase 1 — Player movement and camera
- Implement/refine first-person movement.
- Walking, sprinting and crouching.
- Configurable sensitivity.
- Collision-safe camera.
- Interaction and pause input.
- Movement audio hooks.

Acceptance: consistent movement; crouch works; sprint/crouch states do not conflict; pause/resume works; no introduced errors/warnings.

## Phase 2 — Interaction and inventory
- Raycast interaction or reuse existing framework.
- Prompts.
- Pickup.
- Four-slot inventory.
- Inspect/use.
- Stable item IDs.
- Journal storage for documents.

Acceptance: valid pickup/use works; invalid use gives clear feedback; no duplicate items; documents do not consume slots.

## Phase 3 — Hiding and capture
- Hiding spot component/interface.
- Under-bed and wardrobe hiding.
- Camera transitions.
- Enemy inspection hooks.
- Capture cinematic.
- Checkpoint restoration.

Acceptance: safe enter/exit; no camera/collision bugs; capture reliably restores checkpoint; no softlock.

## Phase 4 — Noise and perception
- Noise event data.
- Noise from movement and interactions.
- Hearing.
- Vision cone and line-of-sight.
- Suspicion accumulation/decay.
- Development debug visualisation.

Acceptance: sprint louder than walk; crouch quieter; walls block vision; enemies investigate noise sources; detection consistent.

## Phase 5 — Raghav AI
- Patrol, suspicious, investigate, search, chase, capture.
- Authored patrol routes.
- Door/navigation handling.
- Tune parameters.

Acceptance: correct state transitions; no wall vision; search ends; chase can be escaped; enemy does not permanently block progression.

## Phase 6 — Meera AI
- Patrol schedule.
- Cautious investigation.
- Dialogue/event triggers.
- Route blocking/calling Raghav where scripted.
- Distinct movement/reaction tuning.
- Story-state conditions.

Acceptance: Meera differs meaningfully from Raghav; actions tied to story/gameplay; no random progression blockage.

## Phase 7 — Greybox house and navigation
- Build greybox exterior/interior.
- Create all rooms and connecting routes.
- Doors, locks and progression gates.
- Patrol routes.
- Validate navigation, sightlines and hiding spots.
- Basic navigation lighting.

Acceptance: property traversable according to progression; no major navigation holes; enemies navigate; rooms have purpose.

## Phase 8 — Puzzle and objective framework
- Reusable puzzle state framework.
- Item-to-object use.
- Date/combination puzzle.
- Electrical panel.
- Generator.
- Recording cabinet.
- Shed combination.
- Gate mechanism.
- Objective progression.
- Puzzle/checkpoint persistence.

Acceptance: clues discoverable; puzzles save/restore; no essential object permanently lost; no accidental objective skipping.

## Phase 9 — Story implementation
- Dialogue and story flags.
- Documents and photographs.
- Recordings.
- Environmental story events.
- Chapter transitions.
- Evidence tracking.
- Final dialogue choice.
- Three endings.

Acceptance: story understandable; evidence persists; optional clues do not break progression; all endings reachable.

## Phase 10 — Sketchfab assets and visual production
- Verify integration availability.
- Search suitable assets.
- Verify licences and commercial rights.
- Create asset register.
- Present proposed list for owner approval.
- Import approved models.
- Fix scale, orientation, materials and textures.
- Configure colliders and LODs.
- Replace greybox incrementally.

Acceptance: every third-party asset has verified licence record; no unapproved imports; no broken materials; consistent art style.

## Phase 11 — Audio, UI and accessibility
- Main menu, pause menu, inventory, journal and objective UI.
- Subtitles and subtitle settings.
- Audio mixer categories.
- Footsteps and surface audio.
- Enemy audio cues.
- Ambience and scripted audio.
- Graphics/control settings.
- Key rebinding if supported by current input setup.

Acceptance: menus work; subtitles readable; audio categories independent; controls clear; settings persist.

## Phase 12 — Save-system hardening
- Versioned save data.
- Checkpoint snapshots.
- Safe save writes.
- Backup save.
- Corrupted-save handling.
- Test save/load across chapters.
- Test capture restoration.
- Test ending/evidence flags.

Acceptance: no lost essential progression; no duplicate item state; deterministic restoration; invalid saves fail gracefully.

## Phase 13 — Polish, playtest and balance
- Refine enemy tuning.
- Improve lighting/atmosphere.
- Character animation polish.
- Object feedback.
- Puzzle clarity.
- Test with at least five first-time players.
- Record confusion/frustration.
- Fix softlocks and unfair detection.
- Optimise scenes/assets.
- Verify accessibility.

Acceptance: new players can complete without developer guidance; no major blockers; capture feels fair; story understandable; performance stable.

## Phase 14 — Release build
- Verify scenes/build settings.
- Create clean Windows build.
- Test on separate Windows PC.
- Verify save location and permissions.
- Verify menus, settings and endings.
- Create installer/package.
- Prepare credits and third-party asset notices.
- Prepare store screenshots, trailer brief and description.
- Archive release source/build information.

Acceptance: reproducible release build, no blocking errors, third-party licences documented, owner approves release.

# 13. Test plan

| Area | Acceptance criteria |
|---|---|
| Movement | No collision/camera clipping |
| Interaction | Required objects usable |
| Inventory | No item duplication/loss |
| AI | Enemies respect walls/line of sight |
| Hearing | Consistent noise detection |
| Hiding | No visibility through hiding geometry |
| Capture | Correct checkpoint restored |
| Puzzles | Discoverable clues |
| Progression | No permanent softlocks |
| Story | All endings work |
| Saving | Data survives restart |
| Performance | Stable on target hardware |

First-time-player test with at least five people. Observe where they get lost, which puzzles confuse them, whether detection is understandable, whether hiding is used naturally, whether the story holds attention and whether capture feels fair. Do not explain puzzle solutions during the test.

# 14. Out of scope for version 1.0

Do not add without explicit owner approval:
- Combat/weapons.
- Multiplayer.
- Procedural rooms.
- Open world.
- Complex relationship simulation.
- Randomised endings.
- Large crafting system.
- Skill trees.
- Unnecessary collectibles.
- Additional playable characters.

# 15. Required report after every phase

Claude must report:
1. Phase number and name.
2. Files created (full relative paths).
3. Files modified (paths and reason).
4. Systems implemented (specific behaviour).
5. Tests run (exact names/commands).
6. Test results (passed/failed/not run).
7. Build result (exact status or not run).
8. Known issues.
9. Asset/licence changes.
10. Git status (do not commit/push).
11. Manual verification steps.
12. Ask owner to approve the next phase.

Never claim a test/build passed unless it was actually executed and output inspected.

# 16. First instruction to Claude

> Read the complete `THE_HOUSE_HAS_NO_EXIT_GDD_AND_CLAUDE_BUILD_PLAN.md` document. Treat it as the authoritative game design and phased production specification.
>
> Start with Phase 0 only. Inspect the existing repository, Unity project, project instructions, documentation, scenes, scripts, packages and assets. Do not modify files or project settings. Do not install or update packages. Do not import assets. Do not commit or push.
>
> Report the actual project state, identify what exists and what is missing, flag conflicts with the GDD, and propose the smallest safe implementation plan for Phase 1.
>
> Wait for explicit owner approval before implementing Phase 1. Continue one phase at a time and follow the required phase report format.

# 17. Final creative direction

Arjun wakes up in a bedroom that looks normal.

He hears someone walking outside.

He opens the door carefully.

A family photograph hangs on the wall.

He recognises the boy in the photograph.

It is him.

A voice comes from behind him:

**"Arjun? Why are you awake? Go back to sleep."**

He has to hide.

And he still has not found the front door key.

The game should make ordinary spaces feel unsafe. The player should fear what the people in the house might do, not be bombarded by monsters or cheap jump scares.
