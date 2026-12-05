# Invaders

A **3D action game prototype** developed in **Unity and C#**, focused on gameplay systems, environmental hazards, enemy encounters, checkpoints, moving obstacles, and a boss encounter.

<!-- MÍDIA: inserir GIF ou vídeo curto em docs/media/invaders-gameplay.gif mostrando movimentação, combate, obstáculos e encontro com o chefe. -->
<!-- MÍDIA: inserir captura da arena ou do chefe em docs/media/invaders-boss.png. -->

## Overview

Invaders is a gameplay prototype built around a player navigating a 3D environment while interacting with hazards and combat challenges. The project goes beyond a basic movement prototype by combining several gameplay systems into a single Unity project.

The current codebase includes systems for:

- Player projectiles and damage
- Destructible targets
- Environmental hazards
- Moving platforms and obstacles
- Elevators
- Checkpoints
- A boss with health and vulnerability states
- Boss laser attacks
- Visual effects and laser impacts
- Grid-based movement for the boss structure

## Gameplay Systems

### Combat

The project uses C# components attached to Unity `GameObject`s to implement combat interactions. Targets detect collisions with objects tagged as `ProjetilPlayer`, while the boss core receives damage based on the projectile's configured damage value. fileciteturn36file0 fileciteturn45file0

### Boss Encounter

The boss is implemented as a state-driven gameplay system. `BossCube` controls movement, recharge/vulnerability timing, laser activation, collision detection, visual effects, and the transition between attack states. Its movement uses a bounded grid and randomized directions, while the attack uses raycasting to determine the laser impact point. fileciteturn34file0

The boss laser combines Unity's **Visual Effect Graph**, `LineRenderer`, `CapsuleCollider`, raycasting, and particle effects to create an attack that can dynamically change its size and impact position. fileciteturn34file0

### Environmental Hazards

The prototype contains laser hazards that periodically damage the player. Damage is first applied to the player's shield when available and then to health, using a timing controller to prevent damage from being applied every frame. fileciteturn44file0

Moving obstacles are configured through serializable data, allowing each target to define movement axes, distance, and speed. Objects move away from their initial position and return to it, creating reusable environmental movement patterns. fileciteturn35file0

The elevator system uses `Vector3.MoveTowards` to move a platform between two vertical positions and reacts to the player's position through trigger events. fileciteturn43file0

### Checkpoints

Checkpoints detect the player through Unity trigger events and store the checkpoint transform in the player component. Activating a checkpoint can also enable a related door, connecting progression logic with the environment. fileciteturn42file0

### Target Progression

Targets are tracked through a shared `MoveObstaculos` controller. When all configured targets have been destroyed, the lava hazard is disabled and the platform becomes available, creating a simple gameplay progression mechanism. fileciteturn36file0

## Technologies

- **Unity 6 — 6000.0.4f1**
- **C#**
- **Unity Physics / Colliders** — collision and trigger-based gameplay
- **Raycasting** — boss laser targeting and impact detection
- **LineRenderer** — dynamic laser beam rendering
- **Visual Effect Graph** — laser and impact visual effects
- **Coroutines** — timed and animated boss movement
- **Unity GameObjects & Components** — modular gameplay systems
- **3D assets and materials** — environment and gameplay presentation

The Unity project version is explicitly configured as **6000.0.4f1**. fileciteturn12file0

## Project Structure

```text
Invaders/
├── invaders/
│   ├── Assets/
│   │   ├── GamePlayPrototype/ # Gameplay scripts and prototype systems
│   │   └── ...                # Scenes, materials, effects and assets
│   ├── Packages/              # Unity package configuration
│   └── ProjectSettings/       # Unity project configuration
└── README.md
```

## Running the project

- Install **Unity 6 (6000.0.4f1)**.
- Clone the repository and open the `invaders/` directory through Unity Hub.
- Open the project's main scene from the Unity Editor and run it in Play Mode.

The Unity version is recorded in `invaders/ProjectSettings/ProjectVersion.txt`. No prebuilt executable or automated CI workflow is currently documented in this repository.

## Development Focus

This project demonstrates practical use of Unity and C# for building interconnected gameplay systems rather than isolated mechanics. The codebase particularly explores **component-based design, collision/trigger events, timed state transitions, procedural movement, physics interactions, and visual effects**.

## Status

Personal gameplay prototype. The repository represents an experimental Unity project and development study rather than a finished commercial game.