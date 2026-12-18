# Settings Files

All files live in **`%LOCALAPPDATA%\Tenths`** (paste it in the Explorer address bar to open it). Delete a file to go back to the defaults.

| File | Content |
|---|---|
| `graphs.json` | Layout and preferences of the Analyze window |
| `grab.json` | Settings of the Grab window |
| `references.db` | The [[Reference Laps]] database |
| `Backgrounds\<sim>\*.sat.jpg` | Downloaded satellite images (see [[Track Backgrounds]]) |

Coming from EvoTelemetry: at the first start of Tenths, the old `%LOCALAPPDATA%\EvoTelemetry` folder is copied here (the old one is left as it is, you can delete it). Versions up to 0.2 kept the files next to the `.exe`: they are copied over too, the first time.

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

Game, mode (manual/auto) and folder of the [[Grab Window]]. For Project Motor Racing it also holds the UDP settings; edit them with Tenths closed, because the file is rewritten on exit.

| Key | Meaning |
|---|---|
| `Game` | `acevo`, `pmr` or `acr` |
| `PmrPort` | UDP port of the PMR telemetry (default `7576`) |
| `PmrMulticast` | `true` to join the multicast group (default); `false` if the game sends to `localhost` or to this PC's address |
| `PmrMulticastGroup` | Multicast group (default `224.0.0.150`) |

## `backgrounds.json`

Track data (outline, alignment, turns, georeference), one section per sim (`evo`, `pmr`, `rally`). Optional, and the only file read from next to the `.exe`: if missing, the built-in copy is used. See [[Track Backgrounds]].
