# Blind Spot 🦯

[![Made with Unity](https://img.shields.io/badge/Made%20with-Unity-57b9d3?style=flat&logo=unity)](https://unity.com)
[![Language](https://img.shields.io/badge/Language-C%23-239120?style=flat&logo=csharp)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![Type](https://img.shields.io/badge/Type-Serious%20Game-blueviolet?style=flat)]()
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows)]()
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)]()

> **Blind Spot** is a Unity (C#) serious game that simulates legal blindness, tunnel vision, and complete blindness — players navigate a road environment using 3D spatial audio, a virtual cane, and environmental cues across an additive multi-scene architecture.

---

> [!IMPORTANT]
> This game is designed to be an empathy-building experience. **Level 3 simulates complete blindness** — the screen goes entirely black and navigation relies solely on audio. This is intentional. Use headphones for the best experience.

---

## Overview

**Blind Spot** is a 3D serious game developed in Unity and C# that challenges players to navigate a road environment while experiencing progressively severe visual impairments. As vision degrades across levels, players must shift from sight-based navigation to pure audio-based spatial reasoning — mirroring the real-world experience of visual impairment.

The project was developed as part of a university game development module and was informed by a literature review on serious games, empathy-driven design, and VR-based accessibility simulation. Every system — from the post-processing volume pipeline to the `DontDestroyOnLoad` scene architecture — was built to serve that core design intent.

---

## Gameplay

Players must safely cross roads and navigate the environment using:

- 🔊 **Directional vehicle audio** — hear traffic before you can see it
- 🌍 **Environmental sound cues** — the world communicates through sound
- 🦯 **A virtual cane** — detect obstacles and navigate safely
- ⏱️ **Timing and spatial reasoning** — decisions cost more as vision disappears

Each level strips away more visual information, forcing a complete rethink of how to navigate.

---

## Levels & Visual Impairment Simulations

| Level | Condition | Post-Processing Effect | Navigation Strategy |
|-------|-----------|----------------------|-------------------|
| **Level 1** | Legal Blindness | Blur — reduced clarity, partial visibility | Sight + audio |
| **Level 2** | Peripheral Vision Loss | Vignette — tunnel vision, restricted FOV | Sight + audio (limited) |
| **Level 3** | Complete Blindness | Full black — zero visual information | Audio only |
| **Level 4** | Recovery / Reflection | All effects removed | Full sight restored |

---

## Architecture

### Scene Structure

```
Game
├── NewScene                  ← Persistent environment (never reloads)
│   ├── Player (with DontDestroyOnLoad)
│   ├── SpawnPoints[]         ← One per level
│   ├── ExitPoints[]          ← One per level
│   ├── VehicleSystem
│   └── PostProcessingVolumes[]
│
└── Level Scenes (loaded additively on top of NewScene)
    ├── Level1                ← UI + blur volume trigger
    ├── Level2                ← UI + vignette volume trigger
    ├── Level3                ← UI + full-black volume trigger
    └── Level4                ← UI + volume cleanup
```

Level scenes contain **only UI and level logic**. The 3D environment lives entirely in `NewScene` and is never reloaded — only the UI layer swaps out between levels.

### Core Systems

**`GameManager` (Persistent Singleton)**
```csharp
// Persists via DontDestroyOnLoad — single source of truth for level state
GameManager.Instance.SetCurrentLevel(thisLevelIndex);
GameManager.Instance.SetTargetLevel(nextLevelIndex);
```
Tracks current and target level index. Ensures spawnpoint selection, volume assignment, and UI loading always use the correct level context regardless of how the player reached that level.

**`VolumeManager`**
Manages Unity Post Processing volume profiles per level. Handles weight and priority transitions between impairment simulations and performs a cleanup pass on scene transition to prevent cross-scene volume bleed — the root cause of the Level 3 → Level 4 post-processing persistence bug.

**`SceneLoader` (Custom)**
Orchestrates additive scene loading/unloading, spawnpoint assignment, and UI activation sequencing after each transition.

**Vehicle System**
Waypoint-based vehicle movement with traffic light integration and distance-triggered 3D spatial audio warnings. Built iteratively — detection logic, collision spacing, and traffic light synchronisation were all refined through playtesting.

**Cane Mechanic**
Modelled in Unity ProBuilder and driven by custom interaction scripting. The primary navigation tool during Level 3 (complete blindness) where no visual feedback is available.

---

## Project Structure

```
BlindSpot/
├── Assets/
│   ├── Scenes/
│   │   ├── NewScene.unity            # Persistent environment
│   │   ├── Level1.unity              # Legal blindness
│   │   ├── Level2.unity              # Peripheral vision loss
│   │   ├── Level3.unity              # Complete blindness
│   │   └── BonusLevel.unity          # Complete Vision
│   ├── Scripts/
│   │   ├── Core/
│   │   │   ├── GameManager.cs        # Singleton — level state
│   │   │   └── SceneLoader.cs        # Additive loading pipeline
│   │   ├── Player/
│   │   │   ├── PlayerController.cs
│   │   │   └── CaneInteraction.cs
│   │   ├── Environment/
│   │   │   ├── VehicleController.cs
│   │   │   ├── TrafficLightController.cs
│   │   │   └── WaypointSystem.cs
│   │   ├── Audio/
│   │   │   └── AudioManager.cs
│   │   └── PostProcessing/
│   │       └── VolumeManager.cs      # Cross-scene volume cleanup
│   ├── Prefabs/
│   ├── Audio/
│   └── PostProcessing/
│       └── Profiles/
│           ├── Level1_Blur.asset
│           ├── Level2_Vignette.asset
│           ├── Level3_BlackOut.asset
│           └── Level4_Clear.asset
└── README.md
```

---

## Tech Stack

| | Tool | Purpose |
|---|------|---------|
| 🎮 | **Unity** | Game engine |
| 💻 | **C#** | All gameplay scripting |
| 🔷 | **Unity ProBuilder** | Cane mesh & environment geometry |
| 🎨 | **Unity Post Processing** | Visual impairment simulations |
| 🔊 | **Unity Audio System** | 3D spatial audio & navigation cues |
| 🗂️ | **Unity Scene Management** | Additive scene loading pipeline |

---

## Development Challenges

**Cross-scene post-processing bleed**
Volume profiles from one level persisting into the next caused incorrect visual effects and — in the case of the full-black Level 3 volume — blocked all UI interaction in Level 4. Fixed by implementing a volume cleanup pass in `VolumeManager` that resets weights and disables foreign volumes before the next level's UI activates.

**Incorrect spawnpoints across non-sequential level loads**
Player spawning at Level 1's position when jumping to Level 4 directly. Root cause was stale level index state. Fixed by routing all level context through the `GameManager` singleton — spawnpoint selection now always reflects the actual `TargetLevelIndex`, not whatever was last set.

**Vehicle audio triggering incorrectly**
Horn and proximity sounds firing on the wrong colliders. Resolved through iterative refinement of the distance-based trigger logic and collider layering.

**Traffic light synchronisation drift**
Vehicles and lights falling out of sync during extended sessions. Fixed by centralising timing through `TrafficLightController` instead of independent per-object timers.

---

## Research Background

Design decisions were informed by a literature review examining:

- Serious games as tools for empathy development
- VR and interactive simulation for accessibility awareness
- The role of directional audio in visual impairment navigation
- Progressive difficulty as an empathy-building mechanism

> *Key finding applied to design: interactive mechanics with audio feedback produce stronger empathy outcomes than passive visual simulation alone.*

---

## Screenshots

### Level 1 – Legal Blindness

![Level 1 Gameplay](Media/level1.png)

### Level 2 – Tunnel Vision

![Level 2 Gameplay](Media/level2.png)

### Level 3 – Complete Blindness

![Level 3 Gameplay](Media/level3.png)

### Bonus Level – Complete Vision

![Bonus Level Gameplay](Media/bonusLevel.png)

### Gameplay Demo

![Gameplay GIF](Media/gameplay.gif)
---

## Skills Demonstrated

- Object-oriented C# in a real-time 3D engine
- Multi-scene architecture with additive scene loading
- Persistent singleton state management (`DontDestroyOnLoad`)
- Audio system design — 3D spatial audio, distance falloff, directional cues
- Post-processing pipeline management and cross-scene cleanup
- Accessibility-first and research-informed design
- Iterative development with playtesting feedback loops

---

## Author

Developed by **Gloria Rai**

University Interactive 3D Application and Academic Skills Module — serious games, accessibility awareness, empathy-driven design.

---

## License

This project was developed for educational purposes as part of a university game development module.
