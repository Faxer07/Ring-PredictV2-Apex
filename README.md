# Data files

Ring_PredictV2 reads three JSON files from its `data` folder. Edit them in any text editor: the app notices
a saved change within a second and reloads. If an edit breaks a file, the app keeps the last good data and
shows which file and which entry is wrong. `//` and `/* */` comments are allowed.

Every length is in **meters**. Every position is measured from the **top-left corner of the map picture**,
`x` to the right and `y` down.

The shipped values are real, not placeholders. They come from Ring Predictor V1 (`maps.js` in the repository
root): 10,743 recorded games across the five maps. `tools/export_v1_data.js` rebuilds all three files from it.

## maps.json

A list of maps. Only `name` and `pois` are required.

| Field | Meaning |
| --- | --- |
| `name` | Map name as shown in the app, e.g. `"E-DISTRICT"`. |
| `pois` | The named locations. Each has `name`, `x`, `y`, and optionally `outline`. |
| `pois[].x`, `pois[].y` | Where the name is written on the map. **Placeholder: `0` and `0`** (with no outline) means "not known yet"; the app lists the location but leaves it off the map. |
| `pois[].outline` | Optional list of `[x, y]` corners: the ground that counts as this location. Without it the location is a 110 m disc around its point. |
| `image` | Picture file. Looked up in this folder first, then among the built-in pictures. Without one the map is drawn as a plain panel. |
| `matchImage` | The map as the game draws it, which screenshots are compared with. Same lookup as `image`, which is used when this is left out. Without either, screenshots of this map are not recognized. |
| `otherMatchImages` | More pictures of the same map, as other seasons draw it. A screenshot is compared with all of them. Same lookup as `image`. |
| `sizeMeters` | Width of the map picture, from 100 to 5,000. |
| `ringRadiiMeters` | Radius of Rings 1 to 5, each smaller than the one before. Ring 1 cannot be wider than the map. |
| `otherRingRadiiMeters` | Other ring sizes that can show up in screenshots (older seasons). |
| `pullCenter` | The point the rings are pulled toward. |
| `pull` | `innerMeters`: reach at which the pull starts. `outerMeters`: reach at which it is total. `angleDegrees`: half-width of the allowed directions at full pull. |
| `view` | Center and `spanMeters` (100 to 5,000) of the zoomed-out view. |
| `exampleRing` | Where Ring 2 sits before the first tap. |
| `accuracy` | Per ring: `top1`, `top3` and `ringCenter` are shares of tested games (0 to 1), `gamesTested` how many, `rareEvidence` the evidence below which a ring placement is flagged as rare. Without an entry the app shows `N/A (PLACEHOLDER)`. |
| `note` | A sentence shown under the accuracy figures. |
| `background` | Color behind the picture. |

A map that gives no `sizeMeters` or `ringRadiiMeters` gets stand-in sizes (2,286 m wide, the usual ring radii,
pull center in the middle) and is marked `PLACEHOLDER GEOMETRY` in the app until you add the real ones.

Smallest valid file:

```json
[
  { "name": "E-DISTRICT", "pois": [ { "name": "Resort", "x": 438.5, "y": 442.8 } ] }
]
```

## zoneStats.json

A list of rows, one per map, ring and location.

| Field | Meaning |
| --- | --- |
| `map` | A `name` from maps.json. |
| `ring` | `2`, `3` or `4`: the ring you are predicting from. The app uses the rows for the ring you placed. |
| `poi` | A location `name` on that map. |
| `probability` | Share of recorded games whose last ring closed on this location. A fraction (`0.12`) or a percentage (`12`): any value above 1 is read as a percentage. **Placeholder: `0.00`.** |
| `sampleSize` | Recorded games on this map behind the row. **Placeholder: `0`**, which the app shows as `N/A (PLACEHOLDER)`. |

How the numbers are used: the app spreads the recorded endings over the map, then scales each location's
endings so its share matches `probability`. Raise a location's probability and the odds move toward it.
A location with a probability but no recorded endings gets its share spread around its point.

The shipped rows are the same for Rings 2, 3 and 4, because V1's archive records where each game ended, not a
separate sample per ring. Put ring-specific numbers in if you have them.

Where to put real data for a new location: add it to `pois` in maps.json, then add three rows here
(`ring` 2, 3 and 4) with its measured share and the number of games you counted.

## recordedGames.json (optional)

One entry per map: `map`, and `games`, a list of six numbers per recorded game.

| Column | Meaning |
| --- | --- |
| `endX`, `endY` | Center of the last ring. |
| `ring3dX`, `ring3dY` | Center of Ring 3, relative to the last ring's center. |
| `ring4dX`, `ring4dY` | Center of Ring 4, relative to the last ring's center. |

With recorded games the odds are far finer than location level: they are what V1 used. A map without games
still gets odds from zoneStats.json and the ring rules. Delete this file, or leave the list empty, to
run on zoneStats.json alone.
