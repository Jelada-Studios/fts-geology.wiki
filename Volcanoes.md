## Where volcanoes are

The plate setting decides the volcano:

| type | where | shape |
|---|---|---|
| **Stratovolcano** | subduction arcs | steep layered cone with a narrow crater |
| **Shield** | hot spots, ocean floor | broad, gentle dome holding a wide lava lake |
| **Fissure** | rifts | no cone: a line of spatter ramparts and long lava ponds |
| **Caldera** | hot spots | a huge collapsed hollow ringed by a fault scarp, with a dome rising in the middle |

Each type comes in three sizes. Small ones form in suitable ground as chunks load. Medium ones come from commands or retrogen. Large ones are part of the mod's own terrain: stratovolcanoes about 150 blocks tall, shields and calderas about 400 blocks across. Each volcano is **active**, **dormant** or **extinct**.

At sea you also find shield and strato islands, flooded calderas with a young cone inside, and, along a plume's trail, worn islands, atolls and flat-topped guyots.

## Eruptions

A volcano sleeps, rumbles, then erupts: a fountain of lava, flows down its slopes, volcanic bombs, and a column of ash you can see from 512 blocks away, bending downwind.

![A medium stratovolcano erupting at night](images/07-strato-eruption.jpg)

**It warns you first.** In the last few minutes before an eruption:
- a swarm of small quakes starts under it, and seismographs log the swarm and sound their siren when it gets dense;
- hot springs around it steam harder, geysers go off more often and fumaroles thicken;
- the geothermal probe reads the ground swelling.

**The hazards:**
- **Lava** flows and starts fires. A one-minute eruption sends its flows 100 to 140 blocks down a large volcano; for longer ones raise `volcanoEruptTicks` and `volcanoLavaCoolSeconds` together (three minutes and 30 seconds reach about 200 blocks). Minecraft lava runs only a few blocks over flat ground, so flows end near the volcano's foot.
- **Bombs** land up to 80 blocks past the rim of a large volcano. A bomb falling into lava sinks, so the crater lake does not fill up with rock.
- **Pyroclastic flows** pour out of stratovolcanoes and calderas: clouds of hot ash and gas, faster than you can run, reaching about 200 blocks from a large volcano. They burn, strip leaves, break glass and set wooden buildings on fire.
- **Ash** falls in layers downwind. Three layers bury crops and turn farmland back to dirt. A flat roof gives way under it: glass and wool after two layers, wood after a few, stone at almost a full block, sooner in the rain. Obsidian and metal hold, and sloped roofs shed it. Ash in the air turns the view grey. It washes away about a layer a game day under open sky, faster in rain.
- **Volcanic gas** (carbon dioxide) lies in the crater and in hollows on the slopes. Inside it you get short of breath, slow and dizzy, and after 30 seconds it hurts. It puts out torches and kills plants, so bare ground gives it away.

Ground an eruption burns becomes Volcanic Highland. An earthquake can wake a sleeping volcano.

## Fissure eruptions

A rift between continents, or a hot spot, can wake up the way Reykjanes did in 2023-24:

1. For about a day the ground swells and a swarm of small quakes thickens.
2. A dike of magma runs along the rift in minutes. Over it a narrow graben drops a block or two, and its edges crack open.
3. A fissure hundreds of blocks long opens in a curtain of fire. Its lava runs to low ground and pools.
4. The eruption gathers into a few vents that build small cinder cones, then stops. The lava sets into young basalt: full blocks, or thin Basalt Layers where it ran thin.

Lava stops short of lakes and rivers and cools there into a crust of basalt and obsidian with steam. Under a lake, the fissure blows steam and ash and leaves a tuff ring. Fissure eruptions are rare, happen only near players, and only one at a time. Tiltmeters and GPS stations see them coming.

<!-- image: 08-fissure-eruption.png -->

## Making your own

The **Volcano Igniter** (blaze powder, magma block, obsidian), set on a mountain top, hollows out a volcano under itself and erupts right away.

## Commands and settings

- Operators: `/geology field [strato|shield|caldera|fissure|island|atoll|active|dormant|extinct...] [tp]` finds the nearest large volcano.
- `/geology place strato|shield|caldera|fissure [medium]` builds one where you stand (not in a superflat world).
- `/geology fissure start|here`, then `next`, `info` and `stop`, runs a fissure eruption.
- Settings: `volcanoEruptions` (off, every volcano sleeps for good, the ones already in your world too; from 0.11.2), `volcanoLavaCoolSeconds` (how long a lava flow runs before its front freezes: higher for longer flows; from 0.11.2), `volcanoLavaBudget` (how much lava an eruption pours: more ground covered, not longer flows), `largeVolcanoes`, `volcanoUnrest`, `pyroclasticFlows` (0 turns them off), `volcanicGas`, `ashLoadCollapsesRoofs`, `fissureEruptions`.

Advancement: **Fire Mountain**. The observatory instruments are on [[Instruments and Stations]].

See also: [[Earthquakes]], [[Hot Springs and Geysers]], [[Gases]].
