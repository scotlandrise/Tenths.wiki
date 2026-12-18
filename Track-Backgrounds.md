# Track Backgrounds

Behind the map, Tenths can draw:

1. **Track outline**: a PNG image of the circuit (built in for the supported tracks).
2. **Satellite image** *(experimental)*: aerial photo aligned with the game coordinates.

The default is the outline. Switch with the **Aerial** option in the menu (stored in `graphs.json`).

## Turn labels

If turns are defined for the track, their names are shown. Option: **both** (map and graphs), **track only**, **none**.

## Satellite images

For a georeferenced track, Tenths downloads the image once and keeps it in `%LOCALAPPDATA%\Tenths\Backgrounds\<sim>\<track>.sat.jpg` (with a `.sat.json` file describing it). Currently available: **Road Atlanta**, with public-domain USDA NAIP imagery.

## `backgrounds.json`

Describes, for each track, the outline image, its alignment with the game coordinates, the turns and (optionally) the georeference. The same circuit has different coordinates in each game, so the file has one section per sim, and the outline images are in a folder per sim:

```json
{
  "evo": [ { "track": "road_atlanta-gp", "tracklayoutimage": { ... }, "turns": [ ... ] } ],
  "pmr": [ ... ],
  "rally": [ ]
}
```

| Sim | Section | Images |
|---|---|---|
| Assetto Corsa EVO | `evo` | `Backgrounds\evo\<track>.png` |
| Project Motor Racing | `pmr` | `Backgrounds\pmr\<track>.png` |
| Assetto Corsa Rally | `rally` | `Backgrounds\rally\<route>-<variant>.png`, e.g. `munster-short2_reverse.png` (none yet) |

The sim of a session comes from its file, so a lap from one game never gets the image of the other. A `backgrounds.json` (and images in `Backgrounds\<sim>\`) next to the `.exe` override the built-in ones, so you can fix or add tracks without rebuilding. An old file with a plain list (no sections) is still read, as the `evo` section. See [[Settings Files]].
