New in 0.12.0: heat from hot springs and geysers piped to radiators, and building stone from volcanoes. All of it works in every world. Tough As Nails and Serene Seasons are optional; without them the radiators still melt snow and keep crops through a volcanic winter.

## Geothermal heating

Reykjavik heats its houses with hot spring water, and Hveragerdi grows vegetables in greenhouses warmed the same way. Here a **Heat Exchanger** takes the heat off a geothermal source and **Copper Heat Pipe** carries it to **Radiators**.

### The blocks

| block | recipe |
|---|---|
| Heat Exchanger | 7 iron ingots, 1 block of copper, 1 Copper Heat Pipe |
| Copper Heat Pipe | 8 copper ingots round a water bucket make 8 |
| Radiator | 4 iron ingots, 4 iron bars, 1 copper ingot |

### Setting it up

1. Set the exchanger against a source: in a hot spring's floor beside its warm bed, on a geyser's vent, against a steam vent or a mud pot, or on a well of Well Casing down to a hot reservoir (as for a turbine, see [[Power]]). On a geyser's vent it caps the geyser, as a turbine does.
2. Run pipe from it. Pipe joins other pipe, the exchanger and radiators. It takes water like a slab, so pipe laid through a pool keeps the pool whole.
3. Place the radiators. The front, with the fins, faces you as you place it; pipe joins its back, sides, top and bottom. Radiators side by side pass the heat on, as one bank.

A hot radiator glows, steams faintly and ticks. Right-click a radiator to see where its heat comes from, or why none reaches it. Right-click the exchanger to see what it stands on, how much it gives and where it goes. A radiator goes cold again a while after its exchanger stops: the exchanger was broken, its source went cold, or its chunk is no longer loaded. The field guide has a page on heating (chapter VI).

### How many radiators a source keeps hot

One full source keeps `heatingRadiatorsPerSource` radiators hot (4). By default:

| source | radiators |
|---|---|
| hot spring | 2 while young, 4 once fully grown |
| geyser | the smallest 2 to 4 by its steam, one of Old Faithful's size 6 to 12 (`turbineLargestGeyserFactor`) |
| well at full heat over a grown spring, in the best geothermal ground | 4 |
| steam vent | half a source |
| mud pot | a quarter of a source |

A source away from geothermal ground gives less. Exchangers on one spring or vent share it. On geysers and wells, exchangers and turbines within 8 blocks of each other share the heat, as turbines do.

### Pipe length and loss

- A network reaches `heatingMaxPipeLength` blocks (64) from its exchanger, branches and all, with every pipe and radiator counted. Radiators past that get nothing.
- Heat is lost along the way: `heatingLossPer16Blocks` (0.05) for each full 16 blocks of pipe between the exchanger and a radiator. At the default, a radiator 48 blocks out costs 1.17 radiators' heat.
- When every radiator on a network is hot and the source gives `heatingAmpleRatio` (1.5) times what they need, the heat counts as ample: the radiators run hot and melt one block further.

### Snow and ice

Within `heatingMeltRadius` blocks (3) of a hot radiator, from a block under it to three over, snow and ice melt and no new snow lies or ice forms. This holds in a volcanic winter too. Snow blocks and ice a player placed are left alone (snow layers melt whoever laid them), and ice melts only on water.

### Rooms

A radiator warms only what it can see. A room is closed by full blocks (stone, glass, leaves), slabs, stairs, walls, panes, iron bars and shut doors, trapdoors and gates. An open door is a gap. Air, carpets, snow layers, torches, chests, beds, fences and plants do not close a room. A radiator in the next room does not count.

### Crops in heated rooms

With `heatingGreenhouse` (on), a crop that a hot radiator can see is kept, as in a greenhouse:
- it must be within `heatingWarmthReach` blocks across (6), at most three blocks above the radiator or one or two below it;
- a field behind a wall is not in the room;
- a radiator two or three blocks under a crop, within two blocks across, keeps it without being seen, as floor heating;
- the crop still needs its light and watered farmland.

A volcanic winter does not slow a kept crop. With Serene Seasons it is in season all year: it grows at its summer pace, under glass or not, takes bone meal and is never broken by the season.

A hot spring does the same for crops on watered farmland within 8 blocks of it (`hotSpringGreenhouse`, with Serene Seasons). See [[Hot Springs and Geysers]].

### Tough As Nails

None of this needs Tough As Nails. With it installed, a thermometer in hand shows each warmth:
- **Radiators** (`heatingToughAsNails`): a hot radiator in sight in a closed room, within `heatingWarmthReach` (6 blocks across, three up or down), makes you one step warmer, or two when its exchanger has heat to spare. It never takes you past warm.
- **Geothermal warmth** (`tanGeothermalWarmth`): within 12 blocks of a geyser's vent, 8 of a hot spring's bed (soaking in it too), or 4 of a steam vent, mud pot or block geyser, you are one step warmer, never past warm, outdoors as well.
- **Volcanic stone houses** (`tanStoneHouse`): see below.
- **Volcanic winter** (`tanVolcanicWinter`): one step colder for every `tanWinterStepDegrees` (7) degrees of the winter's cold, at most two. It is not felt deep underground.

Radiators and the stone house do not work while you are burning, in water or in powder snow.

## Volcanic building materials

Roman concrete was lime mixed with the volcanic ash dug at Pozzuoli, and it still holds up the Pantheon's dome. Naples and Pompeii are built of tuff.

### Ingredients

- **Pozzolana:** 1 Volcanic Ash makes 1. With Create, a millstone turns 1 tuff into 2 pozzolana, with a 10% chance of pumice.
- **Quicklime:** travertine, marble, calcite or dripstone blocks in a furnace or a blast furnace. Create's limestone, and TerraFirmaCraft's limestone, chalk and marble, work too when installed.
- **Pumice:** mined or blasted tuff gives a lump now and then besides itself (`pumiceFromTuffChance`, 0.04). Each level of Fortune adds half as much again (6%, 8%, 10%), and Silk Touch gives none. Volcanic ash four layers deep or more drops pumice 6% of the time, not with Silk Touch.

### Roman concrete

- **Roman Concrete Mix:** 1 Quicklime, 3 Pozzolana and 4 gravel, tuff or pumice (in any mix) make 8.
- The mix sets into **Roman Concrete** at once in water, as concrete powder does. Out of water it sets on its own in about `romanConcreteCureDays` game days (1), in the open, under a roof or underground alike. It sets only near a player. At 0 it sets only in water.
- Roman concrete has a blast resistance of 15. In a quake it comes to the same damage a degree of Mercalli later than ordinary concrete. A column of it carries 400 blocks, and it vaults up to 8 blocks over open air, as arches and domes. It is in the block tag `fts_geology:quake_resistant`, which a pack can add its own blocks to.

### Tuff and pumice stone

| block | recipe |
|---|---|
| Polished Tuff | 4 tuff make 4, or 1 tuff in the stonecutter |
| Tuff Bricks | 4 polished tuff make 4, or tuff or polished tuff in the stonecutter |
| Pumice Block | 4 pumice make 1; it crafts back into 4 pumice |

With the Trials mod installed, the polished tuff and tuff brick recipes are left out and its own tuff blocks are used.

Tuff is light stone, about 0.6 of an ordinary stone's weight, and pumice about 0.35. A wall of it weighs less on what carries it, and a roof of it carries more ash before it gives way: a layer more for tuff, two more for pumice.

### Volcanic stone houses

With Tough As Nails and `tanStoneHouse` on, a room walled and roofed mostly with volcanic stone keeps you one step nearer neutral: icy to cold, cold to neutral, hot to warm, warm to neutral. Tuff cave houses and thick basalt walls work this way.
- At least `tanStoneShare` (0.6) of the walls and roof found round you must be volcanic stone. A closed door and glass count as wall, not stone.
- You need a roof over you and walls on nearly every side within `tanShelterReach` blocks (8). One open door or window gap is allowed.
- Volcanic stone is the block tag `fts_geology:insulating_stone`: tuff, basalt, polished and smooth basalt, rhyolite and its polished, slab, stair and wall forms, pumice block, tuff bricks, polished tuff and Roman concrete, and the Trials mod's tuff blocks.

The stone house counts first and a radiator after it, so a tuff house with heat to spare warms even an icy night to warm.

## Commands

- `/geology heating`: the exchangers loaded, the radiators kept hot and the work done; with Serene Seasons, how often crops by hot radiators were kept in season.
- `/geology tan [player]`: the shelter round you or that player, its share of volcanic stone, the radiators in sight, warm ground near geysers and springs, the volcanic winter's cold, and what Tough As Nails makes of it all.

Both are for operators.

## Settings

- Heating: `heatingEnabled` (turns all of it off), `heatingRadiatorsPerSource` (4), `heatingMaxPipeLength` (64), `heatingLossPer16Blocks` (0.05), `heatingAmpleRatio` (1.5), `heatingMeltRadius` (3), `heatingMeltSamples` (12), `heatingWarmthReach` (6), `heatingToughAsNails`, `heatingGreenhouse`.
- Tough As Nails: `tanStoneHouse`, `tanStoneShare` (0.6), `tanShelterReach` (8), `tanGeothermalWarmth`, `tanVolcanicWinter`, `tanWinterStepDegrees` (7).
- Materials: `romanConcreteCureDays` (1), `pumiceFromTuffChance` (0.04).

See also: [[Hot Springs and Geysers]], [[Power]], [[Water and Soil]], [[Volcanoes]].
