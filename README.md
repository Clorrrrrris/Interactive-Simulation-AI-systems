# Interactive Simulation & AI Systems

A collection of interactive simulation, game AI, and pathfinding projects implemented in Unity, focusing on custom physics systems, motion planning, decision-making architectures, and real-time gameplay systems.

## Overview

This repository contains multiple projects exploring core topics in simulation systems and game AI, including:

- custom physics engines
- collision detection and response
- Reduced Visibility Graph (RVG) pathfinding
- terrain-aware navigation
- Hierarchical Task Network (HTN) planning
- real-time gameplay systems
- procedural environment generation
- AI behavior management

The projects emphasize algorithmic correctness, system-level architecture, and interactive simulation without relying heavily on built-in game-engine automation.

---

# Projects

## 1. Interactive Mini-Game System (`01-first-person-mini-game/`)

Implemented a complete first-person mini-game level with dynamic collectibles, projectile-based interactions, procedural platform generation, and game-state management.


### Tech Stack

- Unity
- C#
- Unity Starter Assets

---

## 2. Custom Pinball Physics Engine (`02-pinball-physics-engine/`)

Built a fully custom 2D pinball simulation in Unity without using built-in physics or colliders.

### Tech Stack

- Unity
- C#
- Custom physics simulation

---

## 3. Terrain-Aware RVG Pathfinding System (`03-rvg-pathfinding/`)

Implemented a fully custom pathfinding framework using Reduced Visibility Graphs (RVG) with terrain-aware navigation and heuristic search optimization.

### Results

| Map | Naive RVG cost | Improved RVG cost | Reduction |
|---|---|---|---|
| 1 | 311.91 | 232.51 | 25.5% |
| 2 | 705.71 | 663.45 | 6.0% |
| 3 | 816.72 | 735.63 | 9.9% |
| 4 | 535.53 | 495.70 | 7.4% |

- Improved RVG produced lower-cost traversal paths than naive RVG on every test map
- Successfully balanced geometric path length against terrain traversal cost
- Demonstrated terrain-aware route optimization in dynamically generated environments

<p>
  <img src="03-rvg-pathfinding/screenshots/rvg_1.png" width="48%" alt="RVG pathfinding map 1">
  <img src="03-rvg-pathfinding/screenshots/rvg_2.png" width="48%" alt="RVG pathfinding map 2">
  <img src="03-rvg-pathfinding/screenshots/rvg_3.png" width="48%" alt="RVG pathfinding map 3">
  <img src="03-rvg-pathfinding/screenshots/rvg_4.png" width="48%" alt="RVG pathfinding map 4">
</p>

*Yellow: visibility-graph edges. Red: final path. Numbers: terrain cost per region. The console shows naive vs. improved path cost.*

### Tech Stack

- Unity
- C#
- A* Search
- Dijkstra Algorithm
- Computational Geometry

---

## 4. HTN-Based AI Planning System (`04-htn-npc-ai/`)

Built a Hierarchical Task Network (HTN)-based AI system with forward planning, task decomposition, and dynamic behavior switching.

### Tech Stack

- Unity
- C#
- HTN Planning
- AI State Management
- Behavior Systems

---

# Third-Party Assets

The mini-game uses two third-party packages: Unity Starter Assets (first-person controller) and the Supercyan Free Forest Sample (environment art).

---

# Repository Structure

```text
01-first-person-mini-game/   # Interactive mini-game system
02-pinball-physics-engine/   # Custom pinball physics engine
03-rvg-pathfinding/          # RVG pathfinding system
04-htn-npc-ai/               # HTN-based AI planning system
