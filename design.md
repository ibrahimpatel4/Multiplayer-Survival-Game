# Design notes

[Back to the project](../README.md)

## Choosing the scope

I asked 18 people about the initial concept. Twelve preferred 3D, while the vote on an item shop was split nine to nine. I chose Unity because I already knew the editor and wanted time to experiment with enemy behaviour and procedural generation.

I originally planned accounts and saved player levels. I dropped persistent accounts from the final scope and used display names for the multiplayer leaderboard. This kept the work focused on getting people into a match.

## From lobby to leaderboard

| Script | Responsibility |
| --- | --- |
| Launcher.cs | Connect to Photon, display available rooms and handle creating or joining a room. |
| PlayerSpawner.cs | Manage the local player’s spawn and respawn. |
| MatchManager.cs | Track match state, player records, score and the end of a round. |
| LeaderboardPlayer.cs | Display a player’s name, kills and deaths. |

## Following a moving target

The zombie starts idle. It can wander while searching, chase a visible player and attack at close range. If the player moves away, the zombie can resume chasing. A dead zombie stops pursuing the player.

I tested two questions separately. Did the enemy switch to the intended behaviour? Did its path change when the target moved? The first checks the state machine and the second checks pathfinding.

## Two uses of recursion

In the maze generator, the algorithm starts at a grid cell, shuffles four directions and explores neighbouring cells. It stops extending a branch when the candidate cell already has too many open neighbours.

In tic-tac-toe, minimax explores possible future moves to choose a response. The test sessions produced draws and computer wins. That observation alone cannot prove the opponent is unbeatable.
