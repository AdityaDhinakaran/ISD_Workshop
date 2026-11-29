# Coin Collector Game

A 2D arcade-style game built using **Unity 6 and C#**, where players control a catcher to collect falling coins, avoid bombs, and reach a target score before running out of lives.

## Overview

**Coin Collector** is a reflex-based arcade game that combines simple controls with progressively engaging gameplay. Coins and bombs spawn at random horizontal positions and fall from the top of the screen. The player must collect coins to increase their score while avoiding bombs that reduce their remaining lives.

The objective is to collect **20 coins** without losing all three lives.

## Features

- **Player Movement:** Control the catcher horizontally using the left and right arrow keys.
- **Dynamic Object Spawning:** Coins and bombs spawn at randomized horizontal positions.
- **Scoring System:** Earn one point for every coin successfully collected.
- **Lives Management:** Start with three lives. Each collision with a bomb reduces the remaining lives by one.
- **Victory Condition:** Collect 20 coins to complete the game.
- **Game Over Condition:** Lose all three lives to trigger the game-over state.
- **Visual Feedback:** Dedicated victory and game-over screens with transition effects.
- **Collision Detection:** Uses Unity's 2D physics system and trigger colliders to detect interactions between the catcher and falling objects.

## Controls

| Key | Action |
|---|---|
| ← Left Arrow | Move the catcher left |
| → Right Arrow | Move the catcher right |

## Technology Stack

| Technology | Purpose |
|---|---|
| **Unity 6** | 2D game development and scene management |
| **C#** | Gameplay mechanics and scripting |
| **Unity 2D Physics** | Collision detection and trigger handling |
| **TextMeshPro** | In-game text and UI rendering |
| **Git & GitHub** | Version control and source code hosting |

## Project Structure

```text
Coin_Collector_Game/
│
├── Assets/
│   ├── Prefabs/
│   │   ├── coin.prefab
│   │   └── bomb.prefab
│   │
│   ├── Scenes/
│   │   └── Main.unity
│   │
│   ├── Scripts/
│   │   ├── Catcher.cs
│   │   ├── FallingObject.cs
│   │   ├── GameManager.cs
│   │   └── ObjectSpawner.cs
│   │
│   ├── Sprites/
│   └── TextMesh Pro/
│
├── Packages/
├── ProjectSettings/
└── README.md
```

### Script Responsibilities

| Script | Responsibility |
|---|---|
| `Catcher.cs` | Handles horizontal player movement. |
| `FallingObject.cs` | Manages the behavior and movement of falling objects. |
| `GameManager.cs` | Controls the score, lives, and game states. |
| `ObjectSpawner.cs` | Spawns coins and bombs at randomized positions. |

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Unity Hub
- A compatible Unity 6 Editor
- Git

## Gameplay Rules

1. Collect falling coins to increase your score.
2. Avoid falling bombs to preserve your lives.
3. Reach a score of **20 points** to win.
4. Losing all **3 lives** results in a game over.

## Developer

**Aditya Dhinakaran Thirukonda**

B.Tech – Computer Science and Engineering

*Developed using Unity 6 and C#.*
