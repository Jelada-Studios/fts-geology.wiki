## Real mountains

Collision belts are built from real elevation data (90 m SRTM ground) of the Alps, the Caucasus, the Himalaya, the Karakoram and the Appalachians, shipped inside the jar.

- **Relief world** (the default): the ranges come from the world's own model, with pieces cut from these real ranges tiled over them, at ten metres to a block, under a ceiling at about 8,300 m.
- **Tall and normal worlds**: a belt is laid out from the ranges at their real scale, 10 m to a block in the Tall world and 25 m in the normal one. If you want taller mountains there, `demHeightScale` exaggerates them. It does not act on the Relief world.

In the Tall and normal worlds a belt rises from its own valley floor, not from the sea, and a slow collision makes a lower range. About a third of the belts are old: low, rounded and wooded, like the Appalachians. The front of a belt climbs through foothills first.

![A river valley with the Everest massif in the distance](images/river-valley.jpg)

## Rock of the belts

In the Relief world the whole collision belt is folded rock: gneiss, schist, sills of pale granite, marble and quartzite. In a young belt a long main valley runs down the line where the plates meet, as the Rhône does through the Valais. New worlds.

## Altitude belts

Going up a mountain you pass through six belts, each a biome of its own:

1. **Montane Forest**;
2. **Subalpine Forest**;
3. **Treeline**, with the last spruces and berry bushes;
4. **Alpine Meadow**, with flowers;
5. **Alpine Scree**, scree and bare rock;
6. **Snowfield**, snow and ice.

The lines follow the climate around the mountain. Summer temperature drops 6.5 °C per kilometre, so a boreal range is wooded only at its foot. An Alpine one has trees up to about 1,900 m and snow above about 3,000 m. In the tropics the forest climbs past 3,000 m.

In the Relief world mountains are clothed in their own climates up to the top; the old rule of bare stone above Y 330 does not apply there.

**Lines that follow the faces** (Relief, worlds made with 0.12.0 or later): a face turned to the sun (south and south-west) holds its trees, meadow and bare ground some 25 blocks higher than the line over the country round it, and a shaded face its snow and scree as much lower. A chute down a face carries the snow lower, and a rib between two chutes lets the meadow climb. The lines also wander up and down from place to place, as real ones do.

![Forest on the lower slopes, bare rock and snow above](images/03-altitude-belts.jpg)

Some details:

- Above the tree line no soil holds on a slope steeper than 45 degrees (Relief, new worlds).
- Snow does not lie on a cliff and runs in streaks down steep faces; deep snow follows the climate's own snow line (Relief, new worlds).
- Patches of scree spill down steep ground, thinning toward the treeline.
- Wet slopes keep their plants even when steep, and ledges on wet cliffs stay green.
- No caves are cut above the snow line, so summits are solid.
- Montane Forest and Subalpine Forest are in the `forest` biome tag for other mods, and Subalpine Forest in `taiga` as well.

![Snowy ridges seen from a summit at sunset](images/summit-sunset.jpg)
- Above the snow line only snow animals spawn: goats, rabbits, and with Alex's Mobs snow leopards, bald eagles and froststalkers.

## Glaciers and seasonal snow

- **Glaciers** lie on every high range that is wet enough (Relief, new worlds): ice under the snow in the cirques, glacier tongues that come down below the snow line, a cover of debris on their lower part and moraines at their edges.
- **With Serene Seasons** the snow line comes down and goes up with the season (`seasonalSnow`, on). Snow builds up only while it falls, not all at once.

## Everest, K2 and the Matterhorn

The Relief and Tall worlds have one of each, cut whole from public elevation data (30 m Copernicus data in worlds made with 0.12.0 or later). The seed places them on a mountain belt with no rift running under them, and each has its own biome.

![Everest seen from a river far below](images/02-everest.jpg)

In the Relief world (new worlds):

- Everest stands at 8,200 m and K2 at 7,950 m, both a little under their real heights to fit under the ceiling. The Matterhorn stands at its own 4,478 m, its horn sharp.
- Round its summit a mountain stands whole, and it blends into the land around it further out.
- Its steep faces are its own dark rock, which ends in a ragged edge, in tongues and patches, against the pale beds of the belt below.
- There is ice under the snow and bare ice on the valley floors, no trees or hot ground in the snowy parts, and no volcano nearby.

Each one sits on its real fault, at its real distance:

| mountain | fault | where |
|---|---|---|
| Everest | Main Himalayan Thrust | about 40 km (4,000 blocks) south-southwest |
| K2 | Main Karakoram Thrust | about 70 km south-southwest |
| Matterhorn | Rhône-Simplon fault (strike-slip) | about 30 km north-northwest |

Earthquakes, the fault compass, the geological map and prospecting all read these faults.

- Operators can find them with `/geology find everest|k2|matterhorn [tp]`, which takes you to the summit and names the fault.
- Advancements: **Roof of the World** and **Three Summits**.

See also: [[Plates and Terrain]], [[Rivers, Lakes and Karst|Rivers-Lakes-and-Karst]], [[Weather]], [[Yellowstone]].
