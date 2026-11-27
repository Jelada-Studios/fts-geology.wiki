## Plates

The world seed lays out a set of plates, thousands of blocks across. Every plate is either oceanic or continental and drifts in one direction at its own speed. Where two plates meet, their movement decides what kind of boundary forms, and that boundary decides the land.

Distances to a boundary are measured from the same bent line everywhere, so the mountains, volcanoes, quakes, ores and hot springs of one boundary all line up.

## The Relief world

**FT's Geology (Relief)** is the default world type from 0.12.0. It is 960 blocks tall (Y -64 to 896), with the sea at Y 63 and ten metres to a block across and up, so the ceiling stands at about 8,300 m. Its plates are wider than the Tall world's, and a collision belt is about 9,000 blocks wide (90 km at the world's scale). The mountain belts are tiled from pieces cut from real ranges (see [[Mountains and Landmarks]]).

- Vanilla's large ore veins are off: the ores are in the mod's rocks and ore bodies.
- A spawn point that falls in the sea is moved to the nearest dry, level ground.
- Hollows that had no reason to be there are filled and become alluvial plains, with hills rising from them.
- One [[Yellowstone]] stands in every new Relief world.

The other world types, **FT's Geology** (vanilla height, 25 m to a block) and **FT's Geology (Tall)**, stay in the list.

## The four boundaries

| boundary | what moves | what you see |
|---|---|---|
| **Collision** | two continents push together | fold belts of parallel ridges with V-shaped passes, rising out of foothills. See [[Mountains and Landmarks]]. |
| **Subduction** | an ocean plate dives under another plate | a steep coast dropping into a deep trench offshore, with a line of volcanoes standing back from it |
| **Rift** | two plates pull apart | a flat valley floor between two fault scarps. On a rift between continents the middle sinks deeper, water gathers in its lowest part, and a strip of young basalt runs along the axis. |
| **Transform** | two plates slide past each other | ridges and streams offset sideways. Where the fault steps aside, the ground between drops into a flat basin filled with river silt, like the Bursa plain or the Dead Sea. |

![A rift valley running toward a mountain at sunset, water lying along its floor](images/04-rift.jpg)

Out at sea, plates spreading apart build **mid-ocean ridges** with a valley along their crest, faulted hills and black smokers.

## Rifts in the Relief world

A continental rift has a stepped floor, and its faults wander along it. Down its axis runs one of two things, stretch by stretch:

- a trough with lakes in it;
- deep cracks with basalt walls, overlapping one another side by side. The water in a crack stands at one level across it.

Geothermal fields lie along the cracks, with springs, fumaroles and sinter. The rift floor holds sediment and coal. A stream that meets a crack falls into it and starts again on its far side; a river keeps the crack off. Some stratovolcanoes stand on a rift's shoulder (see [[Volcanoes]]).

## Hot spots

Mantle plumes rise under the plates, wherever they are. Over a plume the ground domes up and gets hot: hot springs, geyser basins, shield volcanoes and lava tubes. As the plate drifts over it, the plume leaves a trail of older, worn-down volcanoes behind. At sea that trail becomes a chain of islands, atolls and drowned flat-topped seamounts.

## Coasts and biomes

- A subduction coast falls straight into its trench.
- In the Relief world a volcanic arc meets the coast smoothly, with no long wall, and the foothills die away towards the shore.
- A river's mouth goes down to the sea floor without a groove or a step (new worlds).
- Land that rises out of the sea gets a land biome, even where the climate would call it ocean.
- Beaches only form at the water's edge.
- Terralith's basalt cliffs appear only where the coast is really basalt: around volcanic islands and plume lavas.

Six biomes come from the plates: **Geothermal Basin**, **Rift Valley**, **Volcanic Highland**, **Orogenic Highland**, **Alluvial Plain** and **Oceanic Ridge**. Mountains get their altitude belts (see [[Mountains and Landmarks]]), and Everest, K2 and the Matterhorn have a biome each. Everything else comes from the vanilla climate, Terralith or other TerraBlender mods. On alluvial plains, crops grow half again as fast (`alluvialCropGrowth`).

## Old worlds

Terrain changes only apply to new worlds. A world made with an older version keeps generating its own version's terrain in new chunks, so no seams appear (terrain revision 24 in 0.11.3, 91 in 0.12.0). See [[Getting Started]].

## Reading it in game

- The **Fault Compass** tells you your plate, its speed and direction, and the type, direction and distance of the nearest boundary. It reads rifts, arcs and fold belts.
- The **Geological Map** fills in rock types and coloured fault lines as you carry it.

Operators can use:
- `/geology plate`
- `/geology find rift|collision|subduction|transform|hotspot [tp]`
- `/geology map`, which hands you a map of the plates and their boundaries: grey continents, dark blue ocean floor, yellow collision and transform belts, red subduction, blue rifts and purple hot spots.

![The operator map from /geology map, held in hand](images/fault-map.jpg)

See also: [[Mountains and Landmarks]], [[Earthquakes]], [[Volcanoes]], [[Yellowstone]], [[Rocks, Ores and Fossils|Rocks-Ores-and-Fossils]].
