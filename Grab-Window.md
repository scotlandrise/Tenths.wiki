# Grab Window

The Grab window reads the telemetry from Assetto Corsa EVO while you drive and saves your laps.

![Grab window](images/grab.png)

## Status

The window shows whether the game is running and ready, whether it is recording, how many laps are in memory and when the last file was saved.

## Modes

| Mode | How it works |
|---|---|
| **Manual** | Laps stay in memory; press **Save** to write them to a file you choose. |
| **Auto** | Laps are saved automatically in the folder set with **Folder...**. |

When switching mode with unsaved laps, EvoTelemetry asks before discarding them.

## Buttons

- **Grab**: start or stop recording.
- **Save**: write the laps in memory to a `.json.gz` file.
- **Folder...**: the folder for Auto mode.
- **Stay on top**: keep the window above the game (useful on a second monitor).

## Files

Laps are saved as compressed JSON (`.json.gz`). The file name is built from track, car and date, so sessions sort naturally in the folder.

Settings of this window are stored in `grab.json` (see [[Settings Files]]).
