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

After rain, **puddles** gather in hollows of ground that cannot take the water (rock, clay, paths, soaked soil) and dry from their edges. They never form on sand. With Puddles & Floods installed, its puddles appear in those same places instead.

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

- **Floods:** heavy rain on ground that is already soaked lifts a river a block over the low ground beside it, two in the heaviest rain, out to about three times its width. It goes down a layer at a time when the rain stops and leaves some mud. In a narrow valley it comes as a flash flood and carries things along.
- **Droughts:** lakes drop a block and refill with the rain.
- **Seasons (with Serene Seasons):** a snow-fed river rises a block or two at the thaw, a Mediterranean one in winter and a monsoon one in summer. In the dry season it drops a block and gravel bars show.
- **Repair:** after a quake, a landslide or a cave collapse, rivers and lakes are laid back at their levels. Water taken out near a player flows back in from beside it, and a part you wall off stays dry.
- **Ponds:** runoff that soaked ground cannot take fills closed hollows as ponds, which dry out layer by layer.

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

A field next to sea water also takes its salt (from 0.11.4). Its crops grow less and less, down to nothing on fully salt ground, whatever else waters them. Rain washes the salt out, a wet game day most of it, and fresh water by the field does too, more slowly. The Soil Moisture Probe shows how salt the ground is.

## Commands

- `/geology water` shows the soil layers, surface water, groundwater, well drawdown and settling here.
- `/geology water weather dry|wet <days> [radius]` plays a drought or a wet spell fast.

See also: [[Weather]], [[Rivers, Lakes and Karst|Rivers-Lakes-and-Karst]], [[Hot Springs and Geysers]].
