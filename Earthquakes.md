## Where quakes come from

Earthquakes happen on plate boundaries, wherever you are. Every 256-block stretch of a boundary keeps its own clock:

- strain builds up over time, and the longer a stretch goes without breaking, the more likely it is to break;
- a stretch that has just broken stays quiet for a while;
- a break loads the stretches at either end, so quakes can travel along a fault;
- sizes follow the Gutenberg-Richter law: many small quakes, few big ones.

On a boundary you feel a large quake every 4 to 5 game days, damaging shaking about every 20 days, and a quake that brings down weak buildings about every 70 days. Small quakes (M2.5 to 5) add about two felt tremors an hour; they do not break the ground.

Depths are realistic. Crustal faults break between a few and 25 km down. A subduction zone's big quakes come from the megathrust at 10 to 45 km, and some small ones come from deep in the sinking slab: felt over a wide area, but doing little harm.

## Feeling a quake

Shaking weakens with real distance, using the Allen, Wald and Worden intensity relation on the world's own scale:

| quake | intensity 12 km away |
|---|---|
| M8 | Mercalli X |
| M7 | Mercalli VIII to IX |
| M6 | Mercalli VI to VII |

An M6 is felt out to 4,000 blocks, the furthest any quake is felt (`quakeFeltRange`). An M4 reaches about 1,200 blocks in the normal world and about 3,000 in the tall one.

First comes the **P wave**: a jolt, a rumble and a countdown on the hotbar to the strong shaking. Then the **S wave** brings the main shaking, longer for bigger quakes. You are told the intensity where you stand.

Without an instrument, that is all you learn. Stand near a seismograph that recorded the quake, or a networked terminal, and you also get the magnitude, distance, direction and depth (`quakeInfoNeedsInstrument`).

After an M5.5 or larger the fault keeps slipping for days: 3 to 5 felt **aftershocks**, the largest about 1.2 smaller than the main shock. A big quake sometimes comes minutes after a **foreshock**.

## What breaks

**The ground along the fault.** The rupture runs along the fault, and what it does depends on the boundary:
- **rift:** the floor between the scarps drops as a tilted block, the axis opens 1 to 4 blocks, and open cracks 2 to 6 blocks deep appear;
- **transform:** ridges and streams shift sideways;
- **collision and megathrust:** the largest quakes, and the ground rises.

Loose slopes slump instead of standing as walls. A building on ground that rises is buried, and one on ground that drops falls in (`quakesBreakBuilds`).

**Buildings further away.** Shaking knocks blocks out of player builds, villages and structures:
- Every block carries what stands on it. Shaken sand and gravel carry nothing, glass and wool little, wood more, stone and brick most, obsidian and metal anything. A column that cannot carry its load falls with what is on it, overhangs drop and thin towers topple.
- Building classes follow the European Macroseismic Scale. Rubble, cobblestone and mud brick collapse around intensity IX, stone and brick a degree later, concrete later still, timber frames later again, and metal last. Obsidian never does.
- Decorations go first: lanterns, torches, pots, candles, paintings and item frames. Dust falls on whoever is inside. Blocks holding items are left alone.

![A village before a strong earthquake](images/10-village-before.jpg)
![The same village after the quake](images/11-village-after.jpg)

**Foundations matter.** A wall standing straight on soil shakes half a degree harder, and on sand, gravel or mud a whole degree harder. A foundation of stone, brick, concrete or metal buried in the ground helps: deeper is better, concrete is best, and one down to rock is better still. A row of slime or honey blocks under the walls lets the ground slide beneath them, and iron bars and chains tie a building together. In a test, an M7 at 12 km took two thirds of the walls of a stone brick house with no foundation, and a fifth of a house on concrete down to rock.

Blocks you place are remembered, so even a sand hut counts as a building. Blocks from building mods count too (`buildingMods`).

**Other effects:**
- **Liquefaction:** wet sand and silt by rivers, on floodplains, on coasts or over shallow groundwater turn to quicksand. Sand boils erupt, buildings sink up to four blocks and tilt, and you can get stuck. Most boils heal within an hour, unless dug into or built over.
- **Landslides:** loose cover on steep natural slopes slides as one mass, trees and all, and piles up at the foot. Days of rain can set one off without a quake.
- **Rockfalls** from bare cliffs, and **cave roofs** caving in along the rupture.
- Soft ground shakes harder, and so does ground in the direction the rupture runs.
- Animals and villagers flee from the rupture.
- Dynamic Trees trees fall whole.

<!-- image: sand-boils.png -->

Fields that are pumped for oil get small quakes of their own, more as the oil runs out.

## Reading a fault's past

Dig a trench 3 blocks deep across a fault, within 16 blocks of its line, and the fault compass reads when that stretch last broke and how often it does. The geological map draws a stretch that broke recently dark and one that is overdue bright.

## Commands and settings

- `/geology quake [subduction|rift|collision|transform [magnitude]]` starts a quake where you stand.
- `/geology quake tremor <magnitude>` makes a small one; `quake aftershocks [clear]` lists or clears pending aftershocks; `quake cancel` stops them.
- Settings: `quakesEnabled`, `quakesBreakBuilds`, `shakingDamage`, `quakeLiquefaction`, `quakeLandslides`, `quakeAftershocks`, `smallQuakes`, and `quakeAmbientInterval` (0 stops the world's own quakes, commands still work).

Advancements: **Felt It**, **The Big One**, **Quicksand**, **Slope Failure**, **On the Paper**, **On the Line**.

See also: [[Instruments and Stations]], [[Volcanoes]], [[Plates and Terrain]].
