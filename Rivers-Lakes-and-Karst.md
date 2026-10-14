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

## River water

Rivers are made of their own block, **River Water** (`fts_geology:river_water`). It counts as water: you can swim in it, boats float, fish live in it and it waters farmland. Unlike vanilla water it never spreads, so the surface can step down a valley block by block:

- at each step the water falls in a curtain into a pool below;
- the texture moves downstream, and boats and swimmers drift with it;
- lakes stay still.

A river's floor tells you where you are: gravel and sand in the mountains, with the bare rock showing where the river has cut into it, sand and clay in the lowlands. Near the sea the bed rises gently to the sea floor and the banks lie back, so a river comes out through a raised coast in an opening valley; the sea floor round a mouth is sand, clay and gravel. A grown river is about four blocks deep (three in the normal world) and a stream one or two; a river keeps within a fifth of its own width and changes by a block at most every sixteen blocks. (Worlds made with 0.11.3 or later.)

Foam gathers at the foot of each step, and leaves and sticks from the trees on the bank drift along until they stop in still water. After a downpour a river turns brown for a day or two. The water's colour also changes by biome: silty green on floodplains, glacial turquoise in the mountains.

## Lakes

A lake is the part of a hollow that lies under water. It stops at its rim and drains through its outlet instead of spilling down the slope. Where it snows, a lake freezes over on top while the river keeps flowing.

Villages are not built in rivers, and canyon carvers leave a rock bridge where they meet one.

![A river running under a rock bridge](images/rock-bridge.jpg)

## Karst

In some plateau country, marble and calcite lie just under the flat layers. There:

- the ground is pitted with shallow, grassy dolines and a few steep-walled collapse pits;
- a small river may drop into a **swallow hole** and keep flowing through a cave under its dry valley. The cave follows the river down and comes out lower, through a slot open to the sky, at the level of the river below;
- closed limestone caves can hold carbon dioxide on their floor (see [[Gases]]).

There is no karst in mountain belts.

<!-- image: 06-swallow-hole.png -->

## With other mods

- **Flowing Fluids:** rivers are still drawn flowing.
- **Embeddium:** rivers are still drawn flowing.
- **Create:** an open pipe end or hose pulley in a river draws plain water, and the river never runs dry.
- **Water level, floods and dams:** see [[Water and Soil]].

## Settings and commands

- `rivers` turns the network off, channels included. It has to be set before the world is made.
- Operators: `/geology find valley|sinkhole|swallowhole [tp]` and `/geology terrain trace` (the nearest traced river).

See also: [[Water and Soil]], [[Mountains and Landmarks]].
