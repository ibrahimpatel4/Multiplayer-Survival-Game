# Multiplayer Survival Game

**Unity 3D · C# · Photon PUN**  
Ibrahim Patel · Independent A-level Computer Science project · 2023–24

I built a first-person survival game to explore two questions. How does an enemy decide when to stop wandering and start chasing a player? How do two players on different computers see the same match unfold?

<p align="center">
  <img src="screenshots/multiplayer.png" alt="First-person view of another player in the multiplayer arena, with the match timer, score, health and weapon temperature visible">
  <br>
  <em>Multiplayer free-for-all with 3 minutes and 43 seconds left on the clock.</em>
</p>

[Design notes](docs/design.md) · [47 manual test cases](docs/testing.md) · [Gameplay gallery](#gameplay-gallery)

This is a project case study. The complete Unity project is no longer available, so the repository contains screenshots and documentation only.

## Gameplay gallery

| Main menu | Zombie survival |
|:---:|:---:|
| ![Menu with options for solo play, joining or creating a room and tic-tac-toe](screenshots/main-menu.png) | ![Zombies approaching the player with health, ammunition and reserves shown below](screenshots/zombie-survival.png) |
| Players can start a solo game, find a room or host a match. | Players manage health and ammunition as enemies close in. |

### How the zombies decide what to do

I separated the decision to chase from the problem of finding a route. A finite state machine handles five states — idle, wander, chase, attack and dead. I used A* pathfinding to guide movement. During testing, I checked whether enemies switched behaviour at the right distance and whether their routes changed when the player moved.

### Multiplayer and match rules

I used Photon PUN to let players create and join rooms. Only the host can start a match. The timer starts at five minutes, and a player reaching three kills ends the round early. I checked both players’ screens to confirm they could see each other move, then tested respawning and leaderboard updates.

### Tic-tac-toe with minimax

I also built a mini-game where the computer uses minimax to compare possible moves. The two boards below show different outcomes from testing.

| Computer win | Draw |
|:---:|:---:|
| ![Three red Os across the bottom row give the computer a win](screenshots/minimax-win.png) | ![Full board with no winning line and a draw message](screenshots/minimax-draw.png) |

One of the first bugs appeared before the player could make a move. Pressing Start did nothing because the board state had not been initialised. I fixed that and checked that the computer placed its opening O.

## Testing and playtesting

I recorded **47 manual checks**. Forty passed on the first run and seven passed after fixes. [Read the test log](docs/testing.md).

- **Spawning outside the map.** In an early multiplayer test, a player could join the room but spawn outside the playable area. I checked spawn placement separately from joining a room and retested it after the fix.
- **A maze players could ignore.** I generated a maze by recursively exploring neighbouring cells in a shuffled order. Playtesters pointed out that they could avoid it entirely. If I revisited the game, I’d start players inside the maze and give them an escape objective.
- **Stuttering during encounters.** Players reported occasional slowdowns around zombies. I’d use the Unity Profiler to measure frame times as enemy counts increase before changing how often enemies update their paths.
