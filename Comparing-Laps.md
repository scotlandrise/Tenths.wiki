# Comparing Laps

## The comparison

After **Compare**, EvoTelemetry aligns the two laps by position on track (not by time), so every point of the graphs compares the same place on the circuit.

- **Gap vs ref**: time difference at the cursor. Positive (red) = you are behind, negative (green) = you are ahead.
- **Diff curve and background**: on graphs with *Show diff* on, the background is red where you lose time and green where you gain.

## Zones

The **Zones** list contains the parts of the lap with the largest time difference, computed from the braking points.

| Column | Meaning |
|---|---|
| Zone N | Zone number |
| 32.9 – 46.4 % | Start and end, as a percentage of the lap |
| +0.325 s | Time lost (red) or gained (green) in the zone |

- Click a zone: it is **highlighted** on map and graphs, with its Δ, without moving the view.
- **Zoom to zone**: zoom map and graphs on it.
- **Full view**: back to the whole lap.
- **Full lap (no zone)**: remove the highlight.

You can also select a zone yourself by **dragging** on a graph or drawing a box on the map.

## The comparison table

Click a point on a graph or the map: the **Comparison** card shows position, gap and, for each channel, the reference value, yours and the difference.
