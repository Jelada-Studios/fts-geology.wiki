## Plates

The world seed lays out a set of plates, each a few thousand blocks across. Every plate is either oceanic or continental and drifts in one direction at its own speed. Where two plates meet, their movement decides what kind of boundary forms, and that boundary decides the land.

Distances to a boundary are measured from the same bent line everywhere, so the mountains, volcanoes, quakes, ores and hot springs of one boundary all line up.

## The four boundaries

| boundary | what moves | what you see |
|---|---|---|
| **Collision** | two continents push together | fold belts of parallel ridges with V-shaped passes, rising out of foothills. See [[Mountains and Landmarks]]. |
| **Subduction** | an ocean plate dives under another plate | a steep coast dropping into a deep trench offshore, with a line of volcanoes standing back from it |
| **Rift** | two plates pull apart | a flat valley floor between two fault scarps. On a rift between continents the middle sinks deeper, water gathers in its lowest part, and a strip of young basalt runs along the axis. |
| **Transform** | two plates slide past each other | ridges and streams offset sideways. Where the fault steps aside, the ground between drops into a flat basin filled with river silt, like the Bursa plain or the Dead Sea. |

![A rift valley running toward a mountain at sunset, water lying along its floor](images/04-rift.jpg)

Out at sea, plates spreading apart build **mid-ocean ridges** with a valley along their crest, faulted hills and black smokers.

## Hot spots

Mantle plumes rise under the plates, wherever they are. Over a plume the ground domes up and gets hot: hot springs, geyser basins, shield volcanoes and lava tubes. As the plate drifts over it, the plume leaves a trail of older, worn-down volcanoes behind. At sea that trail becomes a chain of islands, atolls and drowned flat-topped seamounts.

## Coasts and biomes

- A subduction coast falls straight into its trench.
- Land that rises out of the sea gets a land biome, even where the climate would call it ocean.
- Beaches only form at the water's edge.
- Terralith's basalt cliffs appear only where the coast is really basalt: around volcanic islands and plume lavas.

Six biomes come from the plates: **Geothermal Basin**, **Rift Valley**, **Volcanic Highland**, **Orogenic Highland**, **Alluvial Plain** and **Oceanic Ridge**. Everything else comes from the vanilla or Terralith climate. On alluvial plains, crops grow half again as fast (`alluvialCropGrowth`).

## Reading it in game

- The **Fault Compass** tells you your plate, its speed and direction, and the type, direction and distance of the nearest boundary.
- The **Geological Map** fills in rock types and coloured fault lines as you carry it.

Operators can use:
- `/geology plate`
- `/geology find rift|collision|subduction|transform|hotspot [tp]`
- `/geology map`, which hands you a map of the plates and their boundaries: grey continents, dark blue ocean floor, yellow collision and transform belts, red subduction, blue rifts and purple hot spots.

![The operator map from /geology map, held in hand](images/fault-map.jpg)

See also: [[Mountains and Landmarks]], [[Earthquakes]], [[Volcanoes]], [[Rocks, Ores and Fossils|Rocks-Ores-and-Fossils]].
