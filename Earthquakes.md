## Where quakes come from

Earthquakes happen on plate boundaries, wherever you are. Every 256-block stretch of a boundary keeps its own clock:

- strain builds up over time, and the longer a stretch goes without breaking, the more likely it is to break;
- a stretch that has just broken stays quiet for a while;
- a break loads the stretches at either end, so quakes can travel along a fault;
- sizes follow the Gutenberg-Richter law: many small quakes, few big ones.

Since 0.12.0 quakes come half as often as before (`quakeRecurrenceDays` 16, `smallQuakeRate` 0.5). On a boundary a large quake is felt about once a game week, and damaging shaking (Mercalli VI) comes about once in two game months. A thousand blocks off they are felt as often, and damage is rarer. With the small quakes (M2.5 to 5), a player living on a boundary feels about one quake an hour of play, a third of them faintly. Small quakes do not break the ground.

Quakes happen only in the Overworld.

Depths are realistic. Crustal faults break between a few and 25 km down. A subduction zone's big quakes come from the megathrust at 10 to 45 km, and some small ones come from deep in the sinking slab: felt over a wide area, but doing little harm.

## Distances at the world's scale

A quake's distances follow the world type: the relief and tall worlds are 10 metres a block, the plain FT's Geology type 25 metres a block. A rupture, the range a quake is felt at and the range it damages buildings at are all worked out in kilometres and turned into blocks by that scale. A magnitude 6 tears about 830 blocks of fault at 10 metres a block and 330 at 25.

## Feeling a quake

Shaking weakens with real distance, using the Allen, Wald and Worden (2012) intensity relation:

| quake | intensity 12 km away |
|---|---|
| M8 | Mercalli X |
| M7 | Mercalli VIII to IX |
| M6 | Mercalli VI to VII |

No quake is felt further than `quakeFeltRange` (4,000 blocks). A magnitude 4 is felt about 60 km out: past that range in the 10-metre worlds, and about 2,400 blocks off in the 25-metre one. Buildings are shaken loose up to `quakeDamageRange` (6,000 blocks).

First comes the **P wave**: a jolt, a rumble and a countdown on the hotbar to the strong shaking. Then the **S wave** brings the main shaking, longer for bigger quakes. You are told the intensity where you stand. The warning comes as a station records the P wave, the way real early warning works: at the fault there is hardly any, 3,000 blocks off about six seconds.

Faint shaking, under Mercalli III, reaches only a player at rest: one who has not moved for two seconds, or is asleep (`faintQuakesOnlyAtRest`). Seismographs record it either way.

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
- Villages fall the way buildings do.
- Deep natural quakes shake the surface without opening a fault in it.

<!-- image: sand-boils.png -->

Fields that are pumped for oil get small quakes of their own, more as the oil runs out.

## After the quake

The mod puts back what a quake left half done:
- Slopes settle in pieces of 64 by 64 blocks, the one nearest a player first.
- Hot springs and rivers the ground moved under are rebuilt once the slopes round them stop shedding, after at most `quakeRepairWaitSeconds` (180 seconds, 30 to 1,200), counted from when the ground stopped moving.
- A repaired river follows the moved ground: its water steps down along the flow and never rises. A river bank the quake lowered fills with water, and landslide debris stops at the river's bank.
- A hot spring's pool split by the fault tries to form again on the other side.
- Chests and two-part blocks are kept: a container that cannot be placed drops what it holds, and a split bed, door or double chest is mended or dropped.
- Moving ground is not left half way by a server restart or by `/geology quake cancel`.
- Chunks the ground moved are sent to Distant Horizons again.

## Seismic isolators

The **Seismic Isolator** is a bearing you set a building on. Six iron ingots, two copper ingots and a slime ball make two.
- Each one carries the 5 by 5 patch round it, from its own height up to 48 blocks above. Isolators whose patches touch carry one building between them.
- Over the patch it carries, the shaking breaks nothing, the ground does not liquefy and no landslide starts.
- A fault passing under it lifts or drops the building in one piece, chests and all, as long as the building is at most 96 blocks high and 1,024 columns.

Making one earns the advancement **Safety First**, under **On the Paper**.

## Holding a slope

A slope above your house can come down on it, in a quake or after days of rain. What people build against that works
here too:
- **A retaining wall** at the foot of the slope, of stone, brick or concrete (cobblestone dry-stone walls hold too, a
  little less). Build it as high as the ground it holds, two blocks thick, and set its base a block or more into the
  ground. The ground behind it mostly stays put, and what does slide heaps up behind the wall instead of running on. A
  thin, low or unfounded wall holds less and can lose its top course when the slope comes down against it.
- **A terrace** is a stair of such walls, each step's front a wall.
- **Anchors:** iron bars or chains driven down through the loose soil into the rock under it.
- **Drains:** a column of gravel or a pipe sunk three or more blocks into the slope lets the water out; they help
  against slides in rain.
- **Trees:** roots bind the soil, and a wooded slope slides less than a bare one.

In a test with the same quake shaking eight copies of one steep slope again and again, a sound wall cut the ground that
slid by about two thirds, a thin dry-stone wall by under half, anchors by half, trees by a sixth and a terrace by nine
tenths.

Only blocks you place count as works. A build pasted in with a schematic or WorldEdit can be counted with
`/geology built mark`, and `/geology slope` says what holds the slope where you stand. `slopeSupport` turns it all off.

## Reading a fault's past

Dig a trench 3 blocks deep across a fault, within 16 blocks of its line, and the fault compass reads when that stretch last broke and how often it does. The geological map draws a stretch that broke recently dark and one that is overdue bright.

## Seismographs and the terminal

The Stations tab of a Weather Station Terminal can list the seismographs that read the last quake in the order the P wave reached them: the first in gold, the others with how many seconds later ("+x.x s"). A button switches the list between **By distance** and **By arrival**. Under the map is the last quake the network read: its size, how long ago, and how many stations. Seismographs no longer miss quakes after a server restart. More on [[Instruments and Stations]].

## Commands and settings

All `/geology` commands are for operators, except `/geology report` and `/geology repair`.

- `/geology quake [subduction|rift|collision|transform [magnitude]]` starts a quake where you stand.
- `/geology quake tremor <magnitude>` makes a small one; `quake aftershocks [clear]` lists or clears pending aftershocks; `quake cancel` stops them.
- Settings: `quakesEnabled`, `quakesBreakBuilds`, `shakingDamage`, `quakeLiquefaction`, `quakeLandslides`, `quakeAftershocks`, `smallQuakes`, `quakeRecurrenceDays` (16, was 8), `smallQuakeRate` (0.5, was 1), `faintQuakesOnlyAtRest`, `quakeFeltRange` (4000), `quakeRepairWaitSeconds` (180), and `quakeAmbientInterval` (0 stops the world's own quakes, commands still work).
- A config file made by an older version keeps its own values: change `quakeRecurrenceDays` and `smallQuakeRate` by hand to get the new rate there.

Advancements: **Felt It**, **The Big One**, **Quicksand**, **Slope Failure**, **On the Paper**, **On the Line**, **Safety First**.

See also: [[Instruments and Stations]], [[Volcanoes]], [[Plates and Terrain]].
