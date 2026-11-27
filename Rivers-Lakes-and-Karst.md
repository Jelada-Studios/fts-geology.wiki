## How rivers are made

The mod replaces vanilla rivers with its own network, traced from the land itself:

- every hollow fills up to the lowest point of its rim and spills over there;
- rivers branch and join but never cross;
- every river ends in a lake or the sea;
- a river widens as it gathers water, runs narrow and fast on steep ground, and winds across flat valley floors.

![A river winding down a valley between snowy peaks](images/mountain-valley.jpg)

A river starts as a stream one or two blocks wide. Some rise from a small pool cut into the slope. Above the snow line a river comes out from under a short tongue of blue ice lying up its valley.

<!-- image: ice-tongue.png -->

<!-- image: 05-stepped-stream.png -->

## What is new in 0.12

These come with worlds made with 0.12.0 or later. Older worlds keep their rivers as they were.

- **Rivers cut through ridges.** A river that meets a ridge cuts a gorge through it instead of being dammed. A step in a river can be a waterfall as high as a lake's.
- **Bed profiles** (Relief). A slow river has a wide U-shaped bed, a fast rocky one a V. In a bend the deepest line moves to the outer bank, with a sand spit on the inner one; it goes at most three blocks under the river's own depth.
- **Joins at a slant.** A tributary comes into the main river at about 45 degrees along the flow, with no ridge left between the two waters where they meet.
- **Wide rivers run in one curve** down their valley: no loops, pockets or sharp dog-legs.
- **More streams on mountain slopes.** A stream that meets a rift crack falls into it and starts again on its far side.
- **Rivers past large volcanoes.** A river under a large volcano's cone crosses it in a V valley with slopes of about 40 degrees, not a tunnel. A creek too narrow for a valley cuts a gully about eight blocks deep in the cone's slope.
- **No surface structures in rivers.** Ruined portals, temples, huts and other surface structures are not built in a river.
- **Gone:** straight canals across plains, streams stopping in a dimple, and a dry line of grass between a lake and its river.

## River water

Rivers are made of their own block, **River Water** (`fts_geology:river_water`). It counts as water: you can swim in it, boats float, fish live in it and it waters farmland. Unlike vanilla water it never spreads, so the surface can step down a valley block by block:

- at each step the water falls in a curtain into a pool below;
- the texture moves downstream, and boats and swimmers drift with it;
- lakes stay still.

A river's floor tells you where you are: gravel and sand in the mountains, with the bare rock showing where the river has cut into it, sand and clay in the lowlands. Near the sea the bed rises gently to the sea floor and the banks lie back, so a river comes out through a raised coast in an opening valley; the sea floor round a mouth is sand, clay and gravel. A grown river is about four blocks deep (three in the normal world) and a stream one or two; a river keeps within a fifth of its own width and changes by a block at most every sixteen blocks. (Worlds made with 0.11.3 or later.)

Foam gathers at the foot of each step, and leaves and sticks from the trees on the bank drift along until they stop in still water. After a downpour a river turns brown for a day or two. The water's colour also changes by biome: silty green on floodplains, glacial turquoise in the mountains.

## Lakes

A lake is the part of a hollow that lies under water. It stops at its rim and drains through its outlet instead of spilling down the slope. Where it snows, a lake freezes over on top while the river keeps flowing.

In worlds made with 0.12.0 or later:

- **Shelves** (Relief). A lake is one block deep four blocks out from its shore, two at eight, three at twelve, then one block deeper every two blocks. A lake at sea level keeps the sea's surface.
- **Outlets.** A river leaves a lake at the lake's level. Where the drop beyond is large, it becomes a cascade from a notch in the lake's shelf, and the water never runs uphill out of a lake.
- **Lakes on slopes** stand behind the sill their river crosses, with no wall of water at the end of the valley.
- **Lakes in parts.** Parts of a lake split by a ridge spill over the lowest point of the higher ridge in a cascade.
- **Dry basins stay closed**: shallow lakes, playas and salt crust. The new block **Salt Crust** drops one to three salt (Spelunkery's or Croptopia's salt if one of them is installed).
- **Volcano aprons over lake beds.** A volcano's apron thins out over a lake bed, with no stone wall left under the water.

Villages and other surface structures are not built in rivers, and canyon carvers leave a rock bridge where they meet one.

![A river running under a rock bridge](images/rock-bridge.jpg)

## Karst

In some plateau country, marble and calcite lie just under the flat layers. There:

- the ground is pitted with shallow, grassy dolines and a few steep-walled collapse pits;
- a small river may drop into a **swallow hole** and keep flowing through a cave under its dry valley. The cave follows the river down and comes out lower, through a slot open to the sky, at the level of the river below;
- a lake in karst can drain down a sinkhole into a cave and come out at a spring (new worlds);
- closed limestone caves can hold carbon dioxide on their floor (see [[Gases]]).

There is no karst in mountain belts.

<!-- image: 06-swallow-hole.png -->

## After an earthquake

A river the ground moved is laid again along the moved ground: its water comes down along the flow and never rises. A quake fills the bank it lowered with water, and landslide debris stops at the river's bank. Rivers wait at most `quakeRepairWaitSeconds` (180) before they are repaired. See [[Earthquakes]].

## With other mods

- **Flowing Fluids:** rivers are still drawn flowing.
- **Embeddium:** rivers are still drawn flowing.
- **Create:** an open pipe end or hose pulley in a river draws plain water, and the river never runs dry.
- **Streams Reflowing:** see [[Compatibility]].
- **Water level, floods and dams:** see [[Water and Soil]]. River floods are off by default from 0.12.0 (`riverFloods`).

## Settings and commands

- `rivers` turns the network off, channels included. It has to be set before the world is made.
- Operators: `/geology find valley|sinkhole|swallowhole [tp]` and `/geology terrain trace` (the nearest traced river).

See also: [[Water and Soil]], [[Mountains and Landmarks]].
