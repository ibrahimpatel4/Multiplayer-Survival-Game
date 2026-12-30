# Manual test log

[Back to the project](../README.md)

The original coursework records 47 manual checks. It marks 40 as passes and seven as passes after fixes. The times refer to the original test recording. I have summarised the checks here. These results apply to the original build.


## Controls and player health

| Test | Check | Recorded result | Time |
| --- | --- | --- | --- |
| 1 | Display name | Passed | 00:00 |
| 2 | Scrolling menu | Passed | 00:14 |
| 3 | Menu buttons | Passed | 00:58 |
| 4 | Movement | Passed | 01:14 |
| 5 | Jump | Passed | 01:24 |
| 6 | Equip weapon | Passed | 01:36 |
| 7 | Fire weapon | Passed | 01:40 |
| 8 | Ammunition counter | Passed | 01:50 |
| 9 | Reload | Passed | 02:08 |
| 10 | Damage to player | Passed after fix | 03:40 |
| 11 | Health bar | Passed | 03:49 |
| 12 | Enemy death | Passed | 04:08 |

## Enemy behaviour

| Test | Check | Recorded result | Time |
| --- | --- | --- | --- |
| 13 | Wandering | Passed | 04:21 |
| 14 | Pursuit and attack | Passed | 04:40 |
| 15 | Return to wandering | Passed | 04:53 |
| 16 | Enemy spawn points | Passed | 05:06 |
| 17 | Route generation | Passed | 05:16 |
| 18 | Following a route | Passed | 05:40 |
| 19 | Route update for a moving target | Passed | 06:11 |
| 20 | Return to menu after death | Passed | 06:11 |

## Multiplayer and menus

| Test | Check | Recorded result | Time |
| --- | --- | --- | --- |
| 21 | Room creation | Passed | 06:20 |
| 22 | Joining a room | Passed | 06:35 |
| 23 | Host-only match start | Passed | 06:42 |
| 24 | Spawn within map | Passed after fix | 07:11 |
| 25 | Mutual visibility and animations | Passed | 07:41 |
| 26 | Pre-match firing restriction | Passed | 08:03 |
| 27 | Weapon switching | Passed | 08:23 |
| 28 | Damage during multiplayer | Passed | 08:46 |
| 29 | Respawn | Passed | 09:34 |
| 30 | Kill and death counters | Passed | 10:11 |
| 31 | Five-minute timer | Passed | 10:30 |
| 32 | Leaderboard updates | Passed | 11:11 |
| 33 | Aiming down sights | Passed | 11:46 |
| 34 | Three-kill round limit | Passed | 12:41 |
| 35 | Pause menu | Passed | 12:45 |
| 36 | Resume play | Passed | 12:51 |
| 37 | Leaving a match | Passed | 13:07 |

## Tic-tac-toe

| Test | Check | Recorded result | Time |
| --- | --- | --- | --- |
| 38 | Computer opening move | Passed after fix | 15:27 |
| 39 | Minimax move selection | Passed | 15:50 |
| 40 | Computer opponent results in sample games | Passed | 16:02 |
| 41 | Score updates | Passed | 16:02 |

## Pickups

| Test | Check | Recorded result | Time |
| --- | --- | --- | --- |
| 42 | Health pickup effect | Passed after fix | 19:24 |
| 43 | Health pickup removal | Passed after fix | 19:24 |
| 44 | Ammunition pickup effect | Passed | 19:24 |
| 45 | Ammunition pickup removal | Passed | 19:24 |

## Maze generation

| Test | Check | Recorded result | Time |
| --- | --- | --- | --- |
| 46 | Runtime maze generation | Passed after fix | 21:54 |
| 47 | Variation between maze layouts | Passed after fix | 22:10 |

## What failed during testing

- **24.** Some players appeared outside the playable area.
- **38.** The computer failed to make its first move because the board state had not been initialised.
- **42–43.** Collecting a medkit needed two checks. The player had to regain health and the used pickup had to disappear.
- **10, 46 and 47.** The log also records fixes for damage handling, maze generation and layout variation.
