# Installation

## Requirements

- Windows 10 or 11, 64-bit
- Assetto Corsa EVO or Project Motor Racing (for recording laps; analyzing saved laps works without the game)

Nothing else: the `.exe` contains the .NET runtime and all libraries.

## Download

1. Open the [Releases](../releases) page.
2. Download `Tenths.exe` from the latest release.
3. Put it wherever you like, for example `C:\Tools\Tenths\`.
4. Double-click it.

Settings, reference laps and cached images are kept in `%LOCALAPPDATA%\EvoTelemetry`, not next to the `.exe` (see [[Settings Files]]), so any folder works, `Program Files` included.

## Updating

Replace the `.exe` with the new one. Your settings and reference laps are in `%LOCALAPPDATA%\EvoTelemetry` and are read by the new version.

Coming from **EvoTelemetry**? It is the same app with a new name: put `Tenths.exe` in place of `EvoTelemetry.exe` and everything carries over. If your settings were still next to the old `.exe` (versions before 0.3), put `Tenths.exe` in the same folder for the first start, so they are moved over.

## Windows SmartScreen

The first time, Windows may show *"Windows protected your PC"*, because the file is not signed. Click **More info → Run anyway**.
