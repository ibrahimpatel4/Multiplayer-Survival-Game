# Multiplayer Survival Game

**Unity 3D · C# · Photon PUN**  
Ibrahim Patel · Independent A-level Computer Science project · 2023–24

I built a first-person survival game to explore two questions. How does an enemy decide when to stop looking for a player and start chasing them? And what has to happen for two players on different computers to see the same match unfold?

The project grew into three game modes. This repository documents the design and the original [47 manual tests](docs/testing.md). The complete Unity project is unavailable, so this is a case study rather than a playable build.

## Game modes

| Mode | What I built |
| --- | --- |
| Zombie survival | Players manage health and ammunition while enemies patrol, pursue and attack. Health packs and ammunition pickups help players survive. |
| Multiplayer free-for-all | Players create or join a room. The host starts a five-minute match and the leaderboard tracks kills and deaths. A player reaching three kills ends the round early. |
| Tic-tac-toe | A separate mini-game where a computer opponent uses minimax to evaluate possible moves. |

## How I approached the engineering

**Enemy behaviour.** I separated the decision to chase from the problem of finding a route. A finite state machine handles five states — idle, wander, chase, attack and dead. I used A* pathfinding to guide movement and checked that the route updated as the player moved.

**Multiplayer.** I used Photon PUN for creating and joining rooms. I tested the match from two players’ perspectives, checking that only the host could start it, both players could see each other move and the scoreboard updated after a kill.

**Procedural generation.** I used recursion to generate a maze at runtime. Shuffling the order of the four directions gave the algorithm different routes to explore. During playtesting, players pointed out that they could ignore the maze altogether. If I revisited this, I’d start players inside the maze and give them a reason to find the exit.

## A bug that changed how I tested

In an early multiplayer test, some players spawned outside the map. Joining the room worked, but those players couldn’t take part in the match. I recorded the spawn issue separately and marked it as passed after the fix. I also checked that players could see one another and respawn after being eliminated.

[Read the test log](docs/testing.md) · [Explore the design decisions](docs/design.md)

## What I’d improve

Players reported occasional stuttering during zombie encounters. I’d use the Unity Profiler to measure frame times with increasing enemy counts before changing how often enemies update their paths. I’d also test different spawn rates to offer a choice of difficulty levels.
