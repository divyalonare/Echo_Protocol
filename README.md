# ECHO PROTOCOL — The Lost Signal

Planning and folder scaffold for a standalone Ionic Angular game. Run future ECHO commands from this repository after initialization.

![Proposed home, Cryo Bay 07 and gravity puzzle screens](docs/images/ui-concept.png)

## Where each part belongs

| Folder | Responsibility |
| --- | --- |
| src/app/pages | home, level-select, briefing, game, inventory, pause, results, game-over, settings and how-to-play |
| src/app/components | Shared controls, objective prompts, oxygen display and dialogs |
| src/theme | Colours, typography, safe areas and accessibility styles |
| src/app/models | TypeScript interfaces for levels, actions, player progress and results |
| src/app/levels | Room layouts, stable IDs, spawn points, objectives, exits, hazards, checkpoints and rewards |
| src/app/game-engine/core | Game state machine, simulation clock and frame loop |
| src/app/game-engine/rendering | Canvas camera, sprites, lighting and cached scenery |
| src/app/game-engine/world | Room geometry, obstacles and interactive objects |
| src/app/game-engine/physics | Motion, constraints and collision response |
| src/app/game-engine/input | Keyboard, pointer, touch and gesture mapping |
| src/app/game-engine/systems | Inventory, oxygen, objectives, patrols and detection |
| src/app/game-engine/puzzles | Reusable puzzle rules, reset and completion |
| src/app/sensors | Motion permissions, calibration, orientation and haptics |
| src/app/services | Level loading, local saves and audio |
| src/assets | characters, environments, objects, ui and audio |
| tests | unit for rules, integration for gameplay flows, fixtures for repeatable inputs and saves |
| scripts | Build and verification helpers |
| docs | UI concept, decisions, permission notes and device reports |
| android and ios | Reserved for Capacitor to generate after the first web build |

## First playable milestone

New Game → skippable briefing → Cryo Bay 07 → inspect terminal → collect power cell → align it using tilt or touch → restore power → open door → results → reopen app → verify Level 01 cleared and Level 02 unlocked.

Section 19 and Appendix A put a short motion interaction in Level 01. Level 03 expands that mechanic. For a first failure exercise, try a timed alignment with a checkpoint immediately before it. This is a proposed rule. A retry should retain the power cell.

## Development order and learning plan

Work through each row by building the example, testing it, then recording the outcome.

| Stage | What to build and learn | Check before moving on |
| --- | --- | --- |
| 1. Foundation | Initialize an independent Ionic Angular app, pin compatible dependencies and commit its lockfile. Learn standalone components, routing, dependency injection, bindings and TypeScript types. | A clean install and production build work. Home opens a blank responsive room. |
| 2. Draw a room | Learn Canvas coordinates, logical resolution, pixel density, aspect ratio, camera transforms, draw order, sprite animation and cached backgrounds. | Resize and rotate the viewport. Tapping the door still selects the door. |
| 3. Move the player | Map keys and joystick input to a normalized vector. Learn requestAnimationFrame, fixed time steps, delta limits, bounding boxes and wall collisions. | Moving diagonally gives no speed advantage. Returning from a hidden tab causes no jump. |
| 4. Complete the room | Use typed actions, state transitions and item IDs for inspection, pickup, lock checks, pause, retry and results. | The door stays locked until power returns. A second tap cannot duplicate the cell. |
| 5. Save and recover | Use Capacitor Preferences with browser fallback, JSON validation, version migrations and checkpoint snapshots. | Restart, load a damaged save and simulate storage failure. Warn if progress is session-only. |
| 6. Add motion | Begin with drag input. Feed tilt into the same physics using calibration, smoothing, a dead zone, sensitivity and clamping. Learn listener cleanup and permission handling. | Test on a phone. Deny access, simulate missing readings and switch to touch mid-puzzle without losing progress. |
| 7. Expand puzzles | Define common start, update, reset and completion rules. Learn pointer capture, swipe, long press, double tap, pinch limits and two-finger angle changes. | Interrupt a gesture. Rotation never triggers an accidental drag. Every action has a button or pointer alternative. |
| 8. Add threats | Learn simulation timers, patrol states, sight cones, obstacle tests, noise events and fair warning cues. | A wall blocks detection. Pausing or backgrounding freezes oxygen and patrols. |
| 9. Finish the campaign | Load rooms from data. Track achievements, collectibles, scores, story flags and endings. | Clear all ten rooms in order, then replay an earlier room without duplicating rewards or losing unlocks. |
| 10. Polish and release | Learn Web Audio, volume channels, captions, haptics, reduced motion, contrast, 44px touch targets, offline caching, frame profiling and native packaging. | Verify offline restart, portrait and landscape layouts, reduced effects and the 60 FPS target on mid-range hardware. Record actual results. |

## How one frame works

Keyboard, pointer or calibrated sensor → action → fixed simulation update → collision and puzzle checks → changed game state → Canvas draw and HUD updates.

For example, both dragging and tilting supply a gravity direction. Physics moves the cell. The puzzle checks whether it is docked. The objective system enables the switch. Angular receives the new prompt. Save on important changes, outside the frame loop.

## Level-by-level exercises

| Level | Exercise | Test case |
| --- | --- | --- |
| 01 System Failure | Inventory, switch conditions and simple gravity alignment | Finish with motion disabled |
| 02 Power Grid | Rotate tile connectors and traverse a graph from the source | Disconnected loops supply no power |
| 03 Zero Gravity | Apply acceleration and friction to multiple cells | Recalibration preserves positions |
| 04 Security Breach | Patrol → investigate → alert → search → return | Break sight behind a crate |
| 05 Navigation Core | Combine clues and compare wrapped angles | 359° and 1° are two degrees apart |
| 06 Oxygen Crisis | Sequence valves against a simulation clock | Retry restores a recoverable state |
| 07 Laser Maze | Reflect rays using mirror normals and limit repeated bounces | Facing mirrors cannot hang the game |
| 08 Magnetic Chamber | Combine force, mass, drag and collision constraints | Only marked bodies respond |
| 09 AI Core | Chain puzzle stages with resource decisions | Each checkpoint has a path forward |
| 10 Final Escape | Resolve timed escape and ending conditions | Test escape, disclosure and ORACLE shutdown |

## Working routine

1. Pick one observable outcome and write its success and failure cases.
2. Implement the rule in plain TypeScript and test it with fixtures.
3. Connect input, Canvas feedback and Ionic controls. Play through success, interruption and retry.
4. Record what works, tests run, devices, failures, remaining work and the next step.
5. At release, include setup and build commands, test instructions, asset credits, permission and fallback notes, known issues, hardware results and screenshots of home, gameplay, motion puzzle, pause and results.

Keep saves local. Request motion only after the player chooses it. Leave camera, microphone, magnetometer and additional modes for later. Test desktop, small and mid-range Android phones, tablet and iPhone. Plan for a Mac with Xcode for iOS verification.
