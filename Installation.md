# Installation

## Requirements

- Windows 10 or 11, 64-bit
- Assetto Corsa EVO (for recording laps; analyzing saved laps works without the game)

Nothing else: the `.exe` contains the .NET runtime and all libraries.

## Download

1. Open the [Releases](../releases) page.
2. Download `EvoTelemetry.exe` from the latest release.
3. Put it in a folder of its own, for example `C:\Tools\EvoTelemetry\`.
4. Double-click it.

> **Why a folder of its own?** EvoTelemetry writes its settings (`graphs.json`, `grab.json`) and cached images next to the `.exe`. Avoid `Program Files`, where Windows does not allow writing.

## Updating

Replace `EvoTelemetry.exe` with the new one. Your settings files stay where they are and are read by the new version.

## Windows SmartScreen

The first time, Windows may show *"Windows protected your PC"*, because the file is not signed. Click **More info → Run anyway**.
