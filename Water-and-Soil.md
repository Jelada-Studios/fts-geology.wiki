## Water in the ground

Every chunk keeps track of the water in its ground, in 16 cells:
- the top layer;
- the root zone;
- the deep soil;
- water standing on the surface;
- how far the groundwater has moved from its usual level.

Rain soaks in, and sun and plants dry it out again: fast in a desert, hardly at all in the cold. Sand drains and dries quickly, and clay holds its water. For the ground a game day counts as a week. All this is saved with the chunk and catches up when the chunk loads again.

You can see it in the grass: dry grass turns to straw, and grass over wet ground or shallow groundwater is a deeper green (`soilWaterTint`).

> **Optional, off by default: `soilWaterChangesGround`**
>
> Turn this on in the server config and droughts change the ground too:
> - grass browns in a dry spell, and after a long drought it dies back to bare soil in patches, and no grass spreads until the rain comes back;
> - a field with no water beside it stays moist while its soil is wet, the way rain-fed fields do;
> - crops on a dry field slow down and stop;
> - a hollow that stands in water for two days or more turns to mud, and dries out a few days into a drought;
> - water you pour on dry soil soaks away, fastest in sand and slowest in clay, and mulch keeps the soil under it wet.
>
> Grass within four blocks of water and anything a player placed are left alone. `/geology water weather dry|wet <days>` lets an operator try a drought or a wet spell without waiting.

After rain, **puddles** gather in hollows of ground that cannot take the water (rock, clay, paths, soaked soil) and dry from their edges. They never form on sand, and from 0.12.0 only where the water cannot run off: where there is lower ground within two blocks, no puddle forms, so slopes stay dry. With Puddles & Floods installed, its puddles appear in those same places instead.

## Wells

Place a **Well Pump** on a **Well Casing** that reaches below the water table. It lifts water with FE and gives it out of its sides and top, up to 100 mB a tick. How fast depends on the rock at the bottom of the well:

| rock at the bottom | rate |
|---|---|
| gravel, sand | the most |
| limestone, basalt | good |
| granite, slate | tens of mB a tick |
| clay | a trickle |

Pumping opens a cone of drawdown around the well: deep and narrow in tight rock, almost nothing in gravel. It refills when the pump stops, but many wells can lower a whole plain. A Create pipe end buried just below the water table also draws from the groundwater. The pump also runs on Electrodynamics 120 V.

Pump too much and the effects spread:
- a spring stops when the water drops 2 blocks under it, and a geyser only steams when it drops 3;
- small streams run dry;
- clay and silt plains settle in rings, a block at a time, after cracks open first;
- in soluble rock (limestone, marble, calcite, gypsum), a cave roof that has lost the water's support sinks: first cracks, then a ring dropping a block, then a sinkhole, as on the Konya plain. If the water comes back first, the roof holds.

<!-- image: sinkhole.png -->

New water piled on a thin cave roof, from a dam or a dug pond, can also bring the roof down. It drips and creaks first.

## Rivers rising and falling

- **Floods (off by default from 0.12.0, `riverFloods`):** heavy rain on ground that is already soaked lifts a river a block over the low ground beside it, two in the heaviest rain, out to about three times its width. It goes down a layer at a time when the rain stops and leaves some mud. In a narrow valley it comes as a flash flood and carries things along.
- **Droughts:** lakes drop a block and refill with the rain.
- **Seasons (with Serene Seasons, `seasonalRivers`, on):** a snow-fed river runs high at the thaw, a Mediterranean one in winter and a monsoon one in summer. In the dry season it drops a block and gravel bars show. The high water is laid over the banks only with `seasonalHighWater` on (new, off by default); the low water of the dry season stays either way.
- **Repair:** after a quake, a landslide or a cave collapse, rivers and lakes are laid back at their levels. Water taken out near a player flows back in from beside it, and a part you wall off stays dry.
- **Ponds (off by default from 0.12.0, `rainPondsInHollows`):** runoff that soaked ground cannot take fills closed hollows as ponds, which dry out layer by layer.

`riverFloods` and `rainPondsInHollows` were on by default before 0.12.0. A config file that already exists keeps its old values.

<!-- image: dam-spillway.png -->

## Dams

Build a wall across a river and the water behind it rises layer by layer, to the top of the wall or the lowest point of the valley rim. A stream fills a few blocks a second, a wide river tens. The water is fresh and waters farmland. While the reservoir fills, the river below drops a block. Once it is full, water spills over the lowest point of the crest, where a Create water wheel will turn.

How thick a dam must be depends on how deep the water is:

| material | thickness needed |
|---|---|
| stone | as thick as the water is deep |
| concrete | a little over half |
| wood | about twice |
| earth | three times, and an earth dam that overflows washes out |

A dam that is too thin creaks, leaks and breaks, sending a wave 1 to 3 blocks high down the valley for about a minute.

## Sea water

Sea water is salty. Farmland by the sea is not watered, and a bucket filled at sea holds **Sea Water**, which waters nothing where you pour it. Rivers, lakes, springs, wells and reservoirs are fresh. With Tough As Nails, sea water is dirty water.

**Salt fields** (new in 0.12.0, every world). A field next to sea water also takes its salt. Its crops grow less and less, down to nothing on fully salt ground, whatever else waters them. Rain washes the salt out, a wet game day most of it, and fresh water by the field does too, more slowly. The Soil Moisture Probe shows how salt the ground is.

`seaWaterSalty` (on) covers both: with it off, sea water waters fields and leaves no salt.

## Volcanic soil

From 0.12.0, crops grow **three times as fast** on volcanic soil (`volcanicCropGrowth`, 3; 1 to 4):
- on and round a large volcano;
- in the volcanic highland and geothermal basin biomes, and in Yellowstone's caldera;
- on the aprons of small and medium volcanoes;
- wherever an eruption's ash fell, once the ash is two days old.

Fresh ash smothers a field: crops on it grow at half speed. Warm ground over a geyser basin adds a quarter, but never more than four times in all. Bone meal is not changed. The alluvial plain biome has its own boost (`alluvialCropGrowth`, 1.5).

Right-click soil with the Geologist's Hammer and it tells you how fast crops grow there.

**Which plants.** Crops (`#minecraft:crops`) and the plants in the block tag `fts_geology:volcanic_fertile`, when rooted in soil of the tag `fts_geology:volcanic_fertile_soil`. The tag already holds Farmer's Delight rice, Farmer's Respite tea and coffee, Vinery grapes and Farm & Charm tomatoes. Some mods' plants grow on their own random tick and never ask the game's crop event; with `volcanicSoilExtraTicks` (on) they get extra random ticks on rich soil in the chunks round players. Their own rules and Serene Seasons' seasons still apply. Such a plant under a solid roof is not reached; under a glass roof (up to 16 blocks of glass and air) it is.

**Ash as fertiliser** (`ashFertiliserChance`, 0.5). Volcanic ash used on a crop, a stem, a sapling or a berry bush works like bone meal half the time. The ash is used up either way. Crouch to lay the ash on the ground instead.

Crops by a radiator or a hot spring can also grow through the winter: see [[Geothermal Heating and Building|Geothermal-Heating-and-Building]] and [[Hot Springs and Geysers]].

## Commands

- `/geology water` shows the soil layers, surface water, groundwater, well drawdown and settling here.
- `/geology water weather dry|wet <days> [radius]` plays a drought or a wet spell fast.
- `/geology fertile` says whether the extra growth ticks on volcanic soil are on, and counts what they have done.

See also: [[Weather]], [[Rivers, Lakes and Karst|Rivers-Lakes-and-Karst]], [[Hot Springs and Geysers]], [[Geothermal Heating and Building|Geothermal-Heating-and-Building]].
