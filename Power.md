## Geothermal turbine

A **Geothermal Turbine** makes FE from the heat underground, but only if it sits on a real well:

1. Drill straight down and line the hole with **Well Casing** (6 iron ingots make 8). The casing can go down up to 256 blocks (`turbineWellMaxDepth`; 96 before 0.12.0), deep enough for the spring chambers under Yellowstone.
2. The well has to end in one of the mod's hot water reservoirs: a hot spring's bed, the deep chamber a spring or geyser rises from, a steam vent or a mud pot. Lava poured down a hole does not count.
3. Put the turbine on top.

A short well into a pool's bed gives part of the power. A well that reaches a chamber over a bed of magma, 30 to 60 blocks down, gives full power: **80 to 480 FE a tick**. Ground far from plate boundaries and hot spots gives less. Turbines within 8 blocks of each other share one reservoir. FE comes out of the sides and the top.

Where the well reaches a hot spring's own chamber, how far the spring has grown counts too: a bare vent that has only just reached daylight gives a fifth of what a fully grown spring gives.

### On a geyser

Set straight on an active geyser's vent, a turbine caps it: the geyser stops erupting and its steam drives the turbine, with no casing needed. Take the turbine off and the geyser erupts again.

From 0.12.0 the power follows the geyser's size and steam:
- the smallest geyser (magnitude 5) gives what one well at full heat gives, the largest (magnitude 20, the size of Old Faithful) three times that (`turbineLargestGeyserFactor`, 3), and those between are in proportion;
- it gives a fifth at the boil and all of it once the chamber is at its hottest, but a natural geyser never gives less than one well;
- a geyser a player built over lava is worth one well whatever its size, and nothing below the boil.

Small block geysers have no reservoir and give no power.

The rotor spins with the output and slows when it stops. Right-click to see what it makes and why. Use the geothermal probe first to find out whether a well here would reach anything.

<!-- image: turbine.png -->

### Heat instead of power

A **Heat Exchanger** takes heat from the same sources and sends it to radiators. On a geyser or a well, exchangers and turbines within 8 blocks of each other share the heat. See [[Geothermal Heating and Building|Geothermal-Heating-and-Building]].

## Thermoelectric generator

Power with no moving parts. Put its copper plate against something hot (lava, magma, fire, a campfire, a lit gas burner, a standing gas flame or a steam vent) and its fins against water or ice. It turns a few percent of the heat into up to **300 FE a tick**, given out of its other four faces.

## Gas engine and crankshaft

The **Gas Engine** burns methane or hydrogen (biogas works too) at 35% efficiency. It breathes through its front, so methane-laden mine air runs it directly, and exhaust leaves through the top, into a pipe or the world. It warns you when burning badly makes carbon monoxide, and lists why it stopped.

With Create installed, a **Crankshaft** (a Create shaft, an andesite casing and 3 iron ingots) turns Create shafts at 64 rpm. Crouch to place it:
- on a Gas Engine, at either end of its flywheel's axle. At full load it gives about 4,000 SU on methane and 4,700 on hydrogen, and it only takes as much work as the network asks, burning almost no gas when idle;
- on top of a Geothermal Turbine (from 0.12.0). The shaft is served first and the rest goes out as FE; the top face, with the crank on it, gives no FE.

The rate matches Create Crafts & Additions (480 FE a tick = 16,384 SU). Engineer's goggles show the engine's or turbine's work.

The crankshaft needs **Create 6 or later**. With an older Create it is left out of the game and the log says so.

<!-- image: crankshaft.png -->

## Other ways

- A lit gas burner facing up under a Create boiler heats it like a blaze burner.
- A Create water wheel turns in a dam's spillway (see [[Water and Soil]]).

## Electrodynamics

With Electrodynamics, the turbine, gas engine and thermoelectric generator put 120 V on Voltaic wires. The well pump, electrolyser, compressor, separator and fan take 120 V, and refuse higher voltages instead of blowing up, telling you so.

## Settings

`turbineMinFePerTick` (80), `turbineMaxFePerTick` (480), `turbineWellMaxDepth` (256), `turbineLargestGeyserFactor` (3).

A config file that already exists keeps its old values, so a server set up before 0.12.0 keeps a well depth of 96 until it is changed.

Advancements: **Earth Power** and **Hot Ground**.

See also: [[Hot Springs and Geysers]], [[Geothermal Heating and Building|Geothermal-Heating-and-Building]], [[Gas Machines and Oil]].
