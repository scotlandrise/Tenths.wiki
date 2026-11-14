# Analyze Window

The main window. Everything is a **dockable panel**: drag a panel by its title to move it, dock it beside another, or stack it as a tab.

![Analyze window](images/analyze.png)

## Panels

| Panel | Content |
|---|---|
| **Map** | The track with the two laps. Colors show where each lap is faster. |
| **Info** | Lap lists, Compare, Zones and the comparison table. |
| **Graphs** | One panel per graph (speed, throttle, brake, gear, steering...). |

## Info panel

- **Reference** and **Mine** cards: the laps of each session; click to choose.
- **Compare**: enabled when one lap is chosen on both sides.
- **Zones**: where you gain or lose time (see [[Comparing Laps]]).
- **Comparison**: values at the point you clicked.

## Mouse

| Action | Effect |
|---|---|
| Left click | Place the cursor (synced on map and graphs) |
| Left drag | Select a zone |
| Middle drag | Pan |
| Wheel | Zoom |
| Double click | Fit everything |
| Right click on a graph | Graph menu (channels, Y range, title...) |

## Remembered between sessions

Theme, graphs, turn labels, background type and the window size/position (including maximized) are saved in `graphs.json` when you close the app.
