# Settings Files

All files live **next to `EvoTelemetry.exe`**. Delete one to go back to the defaults.

## `graphs.json`

Layout and preferences of the Analyze window, saved on close.

```json
{
  "Version": 2,
  "DarkTheme": false,
  "Aerial": false,
  "TurnLabels": "both",
  "Window": { "X": 120, "Y": 80, "Width": 1600.0, "Height": 1000.0, "Maximized": true },
  "Graphs": [
    { "Name": "graph1", "Title": null, "Channels": ["speed"], "Visible": true,
      "ShowDiff": true, "YMin": null, "YMax": null, "CenterLine": null }
  ]
}
```

| Key | Meaning |
|---|---|
| `DarkTheme` | Dark theme on/off |
| `Aerial` | Satellite background instead of the outline |
| `TurnLabels` | `both`, `track`, `none` |
| `Window` | Size, position and maximized state of the main window |
| `Graphs` | One entry per graph: channels, visibility, diff, Y range, center line |

## `grab.json`

Mode (manual/auto) and folder of the [[Grab Window]].

## `backgrounds.json`

Track data (outline, alignment, turns, georeference). Optional: if missing, the built-in copy is used. See [[Track Backgrounds]].
