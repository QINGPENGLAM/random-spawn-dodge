# Random Spawn Dodge

A small 2D Unity survival game. The player moves horizontally to find the safe gap in repeated rows of falling blocks while the obstacle speed increases over time.

## Gameplay systems

- Horizontal player movement with screen-boundary clamping
- Procedurally selected safe lane in each obstacle row
- Repeating block spawner
- Increasing fall speed/gravity
- Time-based score
- Slow-motion game-over effect and scene restart

## Open the project

The project was created with **Unity 2021.3.13f1**.

1. Install a compatible Unity 2021.3 LTS editor.
2. Clone this repository.
3. Open the repository root with Unity Hub.
4. Open `Assets/main level.unity`.
5. Enter Play mode.

## Source files

The gameplay is concentrated in a small set of C# scripts:

- `Assets/scripe/Player.cs`
- `Assets/scripe/block.cs`
- `Assets/scripe/blockspawner.cs`
- `Assets/gamemanager.cs`
- `Assets/score.cs`

## Current scope

This is an early Unity learning prototype. It does not include a packaged release, automated tests, persistent high scores, mobile input, configurable difficulty, or production asset documentation.

## Assets and licensing

No complete asset-credit record or repository-wide license is included. Confirm rights before redistribution.
