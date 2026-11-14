# Building from Source

## Requirements

- Visual Studio 2026 (or the .NET 10 SDK)
- Windows x64

## Solution

`EvoTelemetry.slnx` contains three projects:

| Project | Content |
|---|---|
| `EvoTelemetry.Core` | Telemetry model, lap database, analysis (`AnalyzeSession`, `GrabSession`), SkiaSharp renderer, track data. No UI. |
| `EvoTelemetry.Avalonia` | The Avalonia app: Analyze and Grab windows, dialogs, docking. Produces `EvoTelemetry.exe`. |
| `EvoTelemetry` | The original WinForms app (with the realtime overlays). |

Main libraries: Avalonia 12, Dock, SkiaSharp, LiteDB, Newtonsoft.Json.

## Build

```powershell
dotnet build EvoTelemetry.slnx
```

## Publish the single `.exe`

In Visual Studio: right-click **EvoTelemetry.Avalonia → Publish**, profile **SingleExe**. Or:

```powershell
dotnet publish EvoTelemetry.Avalonia -c Release
```

The result is `publish\EvoTelemetry.exe`: self-contained, compressed, all native libraries included. Track data (`backgrounds.json`, outline PNGs) is embedded as resources.

## Branches

- `main`: stable
- `avalonia`: the Avalonia port
