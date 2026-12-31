# Multiplayer Survival Game

![Multiplayer Survival Game](screenshots/multiplayer-game.png)

**C# · Unity 3D · Photon PUN · Artificial Intelligence · Algorithms**

An independently developed 3D survival game featuring three distinct
game modes, real-time multiplayer networking, AI-controlled enemies
and procedural maze generation.

Developed as part of my A-Level Computer Science coursework, this
project explored how algorithms, game mechanics and networking
systems interact within a real-time application.

[Technical Design](docs/design.md) · [Testing Documentation](docs/testing.md)

---

## Project Overview

| Category | Details |
|---|---|
| Developer | Ibrahim Patel |
| Development Period | September 2023 – March 2024 |
| Project Type | Independent A-Level Computer Science Project |
| Game Engine | Unity 3D |
| Programming Language | C# |
| Networking | Photon PUN |
| Development Environment | Visual Studio |
| Game Modes | 3 |
| Documented Test Cases | 47 |
| Assessment Result | 84% (63/75) |

## Key Features

- Real-time multiplayer matchmaking and room management
- AI-controlled enemies using finite state machines
- A* pathfinding for dynamic enemy navigation
- Recursive procedural maze generation
- Minimax-based computer opponent
- Multiplayer leaderboard and score tracking
- Weapon management, ammunition and health systems
- Interactive menus and parallax scrolling

---

## Game Modes

### 1. Zombie Survival

![Zombie Survival](screenshots/zombie-survival.png)

A single-player survival mode where players manage their health,
weapons and ammunition whilst defending themselves against
AI-controlled enemies.

**Technical implementation**

- A* pathfinding for enemy navigation
- Finite state machines controlling enemy behaviour
- Dynamic enemy spawning
- Collision detection and damage handling
- Health and ammunition pickups

### 2. Multiplayer Free-for-All

![Multiplayer Gameplay](screenshots/multiplayer.png)

A competitive multiplayer mode allowing players to create and
join rooms, participate in timed matches and compete through
a synchronised leaderboard.

**Technical implementation**

- Photon PUN networking
- Room creation and matchmaking
- Synchronised player movement
- Player spawning and respawning
- Five-minute match timer
- Real-time kill and death tracking

### 3. AI Tic-Tac-Toe

| Computer Victory | Draw |
|:---:|:---:|
| ![AI Victory](screenshots/minimax-win.png) | ![Draw](screenshots/minimax-draw.png) |

A strategy-based mini-game developed to explore recursive
decision-making and artificial intelligence using the
Minimax algorithm.

The computer evaluates possible future moves and selects
a move based on the outcomes available.

---

## Technical Architecture

### Enemy Artificial Intelligence

I separated enemy decision-making from navigation using
two complementary approaches.

A finite state machine determines how an enemy should behave,
whilst A* pathfinding determines how it should reach its target.

| State | Behaviour |
|---|---|
| Idle | Remains stationary until a transition is triggered |
| Wander | Explores the surrounding environment |
| Chase | Pursues the player using pathfinding |
| Attack | Inflicts damage when within range |
| Dead | Stops movement and interaction |

### Procedural Maze Generation

Implemented a recursive maze generation algorithm that
explores neighbouring cells in a randomised order.

This allows different maze layouts to be generated at runtime,
providing variation between gameplay sessions.

### Multiplayer Networking

Used Photon PUN to manage multiplayer connections, room
creation and match progression.

One of the main challenges was ensuring that players could
observe consistent gameplay events across separate devices,
including movement, spawning and score updates.

[Explore Technical Design →](docs/design.md)

---

## Testing and Validation

I documented 47 manual test cases covering gameplay mechanics,
multiplayer functionality, artificial intelligence and
procedural generation.

| Testing Metric | Result |
|---|---:|
| Total Test Cases | 47 |
| Initially Passed | 40 |
| Passed Following Fixes | 7 |
| Final Recorded Passes | 47 |

### Example Issues Resolved

| Issue | Resolution |
|---|---|
| Players spawning outside the map | Corrected spawn positioning |
| Computer failing to make its opening move | Initialised the game board correctly |
| Health pickups failing to restore health | Updated health handling |
| Pickups remaining after collection | Corrected object removal |

[View All 47 Test Cases →](docs/testing.md)

---

## User Research

Before development, I conducted research using questionnaires
and interviews to understand player preferences and establish
functional requirements.

- Collected questionnaire responses from 18 participants.
- Evaluated preferences between 2D and 3D environments.
- Gathered feedback on gameplay complexity and additional features.
- Used feedback to inform design decisions and future improvements.

---

## Challenges and Lessons Learned

### Debugging Multiplayer Systems

During testing, some players successfully joined a multiplayer
room but spawned outside the playable environment.

This highlighted the importance of testing individual components
of a feature rather than assuming that a successful connection
meant the entire multiplayer process was working correctly.

### Managing Project Scope

One of my biggest lessons was understanding how to balance
technical ambition with development time.

I initially planned to implement persistent player accounts and
progression. Due to time constraints, I prioritised the core
gameplay and networking functionality.

### Designing Around User Feedback

Playtesting revealed that players could ignore the procedurally
generated maze entirely. This taught me that technical complexity
alone does not guarantee an engaging user experience.

---

## Future Improvements

- Introduce adjustable difficulty levels.
- Optimise enemy pathfinding and performance.
- Implement persistent player accounts and progression.
- Introduce objective-based survival missions.
- Improve procedural map generation.
- Expand automated testing coverage.

---

## Project Gallery

| Main Menu | Zombie Survival |
|:---:|:---:|
| ![Main Menu](screenshots/main-menu.png) | ![Survival](screenshots/zombie-survival.png) |

---

## Skills Demonstrated

`C#` `Unity` `Object-Oriented Programming` `Algorithms`
`Data Structures` `Artificial Intelligence` `Networking`
`Recursion` `Software Testing` `Debugging`
`Requirements Analysis` `Software Design`

---

## Source Code Availability

This repository serves as a technical case study of my
original A-Level Computer Science project.

The complete Unity project is no longer available. The
development process, technical implementation and testing
outcomes are documented through preserved coursework,
design documentation and gameplay screenshots.

---

## Author

**Ibrahim Patel**

BSc (Hons) Computer Science — University of Leeds

[GitHub](https://github.com/ibrahimpatel4) |
[LinkedIn](https://www.linkedin.com/in/ibrahimpatel4/)
