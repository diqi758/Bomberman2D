# Bomberman2DModern

A 2D single-player Bomberman-inspired game developed with **Unity and C#** as part of the MI4090 Object-Oriented Programming course at Hanoi University of Science and Technology.

The game features five handcrafted levels, destructible environments, multiple enemy types, a boss encounter, collectible items, and a multi-slot save system.

## Game Overview

Bomberman2DModern is a top-down 2D action game in which the player uses bombs to defeat enemies, destroy obstacles, collect items, and find the exit portal to progress through the campaign.

### Main Features

- **5 fixed levels:** Each level uses a predefined CSV map with a 15 × 13 tile layout.
- **Bomb system:** Timed bombs, cross-shaped explosions, chain reactions, and destructible walls.
- **Enemy AI:** Balloon, Ghost, and Chaser enemies with different behaviors.
- **Boss battle:** BomberKing features two combat phases.
- **Item system:** Collectible items that improve player abilities.
- **Save system:** Three independent save slots for campaign progress.
- **Game progression:** Level completion, scoring, stars, and unlockable levels.
- **User interface:** Main Menu, Pause, Victory, Game Over, and gameplay HUD.

## Screenshots and Demo

Gameplay demonstration:

[Watch the gameplay demo](PASTE_DEMO_VIDEO_LINK_HERE)

Screenshots can be added to this section to illustrate the Main Menu, gameplay, boss encounter, and result screens.

## Download

The Windows release is available on GitHub:

**[Download Bomberman2DModern – v1.0.0](https://github.com/diqi758/Bomberman2D/releases/tag/v1.0.0)**

Download the `Bomberman2D.zip` asset from the release page and extract it before running the executable.

## System Requirements

- Operating System: Windows
- Platform: PC
- Input: Keyboard
- Internet connection: Not required for normal gameplay

## Installation and Launch

1. Open the [v1.0.0 Release page](https://github.com/diqi758/Bomberman2D/releases/tag/v1.0.0).
2. Download `Bomberman2D.zip`.
3. Extract the archive to a folder on your computer.
4. Open the extracted folder.
5. Run the game executable (`.exe`).

Keep the executable and its accompanying data folders together.

## Controls

| Key | Action |
|---|---|
| W / A / S / D | Move the player |
| Arrow Keys | Move the player |
| Space | Place a bomb |
| Esc | Pause the game |

## Gameplay

### Bomb Mechanics

- Bombs detonate after a countdown.
- Explosions spread in four directions.
- Hard walls block explosions.
- Soft walls can be destroyed by explosions.
- Chain reactions are supported.

### Enemies

| Enemy | Behavior |
|---|---|
| Balloon | Basic enemy movement |
| Ghost | Specialized enemy movement |
| Chaser | Uses pathfinding to pursue the player |
| BomberKing | Boss with two combat phases |

### Campaign

The game contains five levels with predefined maps. Players earn scores and stars by completing levels and defeating enemies.

## Save System

The game provides three independent save slots.

Each slot stores campaign progress and relevant player data, including unlocked levels, scores, stars, and audio settings.

## Development

**Engine:** Unity  
**Programming Language:** C#  
**Target Platform:** Windows PC  
**Game Type:** 2D Top-Down, Single Player

The source project is available in this repository.

To inspect or modify the project:

1. Clone or download this repository.
2. Open the project folder using Unity Hub.
3. Open the project with a compatible Unity Editor version.
4. Open the `MainMenu` scene to start the game in the Editor.

## Testing

The project includes automated EditMode tests.

The recorded test result is **26/26 Passed** in Unity Test Runner.

Manual gameplay testing was also performed on the Windows build.

## Project Structure

```text
Bomberman2DModern/
├── Assets/
│   ├── Scripts/
│   │   ├── BombSystem/
│   │   ├── Characters/
│   │   ├── Core/
│   │   ├── Data/
│   │   ├── Events/
│   │   ├── Factories/
│   │   ├── MapSystem/
│   │   └── UI/
│   ├── Scenes/
│   ├── Prefabs/
│   └── ...
├── Packages/
├── ProjectSettings/
└── README.md
```

## Academic Project

Developed for **MI4090 – Object-Oriented Programming** at Hanoi University of Science and Technology.

This project demonstrates the application of object-oriented programming principles, game-system organization, AI pathfinding, event-driven communication, data persistence, and software testing in a Unity 2D game.

## Release

Current release: **v1.0.0**

[View all releases](https://github.com/diqi758/Bomberman2D/releases)
