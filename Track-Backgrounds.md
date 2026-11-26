# Track Backgrounds

Behind the map, Tenths can draw:

1. **Track outline**: a PNG image of the circuit (built in for the supported tracks).
2. **Satellite image** *(experimental)*: aerial photo aligned with the game coordinates.

The default is the outline. Switch with the **Aerial** option in the menu (stored in `graphs.json`).

## Turn labels

If turns are defined for the track, their names are shown. Option: **both** (map and graphs), **track only**, **none**.

## Satellite images

For a georeferenced track, Tenths downloads the image once and keeps it in `%LOCALAPPDATA%\EvoTelemetry\Backgrounds\<track>.sat.jpg` (with a `.sat.json` file describing it). Currently available: **Road Atlanta**, with public-domain USDA NAIP imagery.

## `backgrounds.json`

Describes, for each track, the outline image, its alignment with the game coordinates, the turns and (optionally) the georeference. A file next to the `.exe` overrides the built-in one, so you can fix or add tracks without rebuilding. See [[Settings Files]].
