# Escape Protocol

A 2D stealth-action game built in Unity as a team project. The player moves through guarded environments, manages a limited camouflage resource, avoids or engages enemies, and is scored on both combat and completion time.

I keep this project public because it shows a different side of my software work: contributing features to a shared codebase, integrating gameplay systems, fixing regressions, and working through Git changes across a team project.

## Gameplay systems

- enemy patrol and investigation behavior
- hearing-based detection when the player moves nearby
- dynamic camouflage that consumes a limited energy resource
- melee attacks and stealth executions
- health, HUD, pause, and scene-management systems
- run timer and score calculation
- enemy kill points plus a time-based completion bonus

## My contributions

My commits on the project include work on:

- the stealth / camouflage system and stealth UI
- scoring and run-state logic
- pause-menu behavior and player controls while paused
- level changes and enemy placement
- win-screen changes and gameplay fixes
- integration and cleanup work while the project was being combined

The repository contains work from multiple contributors; this section is meant to separate the parts I worked on from the overall team project.

## Tech

- **Engine:** Unity 6
- **Language:** C#
- **Input:** Unity Input System
- **UI:** TextMeshPro / Unity UI

## Code worth looking at

```text
Assets/Scripts/
├── GameManager.cs       # run state, scoring, camouflage resource, pause state
├── PlayerController.cs  # movement, combat, camouflage, execution input
├── EnemyAI.cs           # patrol and hearing-based investigation
├── RunTimerHUD.cs       # live run timer
├── EnemyVision.cs
└── SceneController.cs
```

## Running the project

This repository was built with **Unity 6000.3.10f1**.

1. Clone the repository.
2. Open the project through Unity Hub with the matching Unity version.
3. Open one of the scenes under `Assets/Scenes/`.
4. Enter Play mode from the Unity editor.
