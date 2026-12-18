# Grab Window

The Grab window reads the telemetry from the game while you drive and saves your laps.

![Grab window](images/grab.png)

## Game

Choose the game at the top of the window: **Assetto Corsa EVO**, **Project Motor Racing** or **Assetto Corsa Rally**. The choice is remembered.

- **Assetto Corsa EVO**: read through the game's shared memory, nothing to set up.
- **Project Motor Racing**: received over UDP. Enable the UDP telemetry in the game options; Tenths listens on port `7576` and the multicast group `224.0.0.150` (both can be changed in `grab.json`, see [[Settings Files]]). Other tools can listen on the same port at the same time. Laps that go through the pits are marked invalid. In **Auto** mode, if no data arrives for 15 seconds (game paused, in a menu or closed) the laps recorded so far are saved and the grab keeps waiting: when the data comes back, the new laps go to a new file. PMR sends only the position of the car: the four wheels are placed around it from the car's size and direction, so the map shows the usual lines.
- **Assetto Corsa Rally**: read through the game's shared memory, nothing to set up. Each stage run is a lap: it starts when the stage clock leaves zero on the start line and ends when the clock stops at the finish, and the lap time is the stage time. A restart before the finish is saved as an invalid lap; a run already going when Tenths opens is skipped. In **Auto** mode a file is saved at every stage finish. The position along the stage is the distance driven over the length of the run, and pauses don't count. If the game leaves the wheel positions empty, the map uses the position of the car.

Saved files record which game they come from.

## Status

The window shows whether the game is running and ready, whether it is recording, how many laps are in memory and when the last file was saved.

## Modes

| Mode | How it works |
|---|---|
| **Manual** | Laps stay in memory; press **Save** to write them to a file you choose. |
| **Auto** | Laps are saved automatically in the folder set with **Folder...**. |

When switching mode or game with unsaved laps, Tenths asks before discarding them.

## Buttons

- **Grab**: start or stop recording.
- **Save**: write the laps in memory to a `.json.gz` file.
- **Folder...**: the folder for Auto mode.
- **Stay on top**: keep the window above the game (useful on a second monitor).

## Files

Laps are saved as compressed JSON (`.json.gz`). The file name is built from track, car and date, so sessions sort naturally in the folder.

Settings of this window are stored in `grab.json` (see [[Settings Files]]).
