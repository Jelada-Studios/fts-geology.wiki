No other mod is required. The mods below are optional and none of them is a dependency; when one is installed, the mod works with it as described. This page is for 0.12.0-beta.1 on Forge 1.20.1.

## World generation

| mod | what happens |
|---|---|
| **Terralith** | **FT's Geology (Relief)** stays the default, and Terralith's biomes come into it through TerraBlender and grow on its terrain with their own ground, except on Yellowstone's plateau. Terralith's Yellowstone and caldera count as live hot spots, with fewer of the mod's springs in Yellowstone. Its basalt cliffs appear only on basalt coasts, and its fortified villages are kept out of rivers. |
| **Biomes O' Plenty, BYG and other TerraBlender mods** | Relief stays the default, and their biomes grow in the mod's worlds with their own ground, except on Yellowstone's plateau. A data pack that brings its own Overworld keeps the Relief generator. |
| **Tectonic** | The vanilla world stays the default. Pick the mod's world under World Type. In Tectonic's own world the quakes, volcanoes, springs and weather still run, but the plates do not follow its mountains. In other world types, the plates are read from the biome layout. |
| **TerraFirmaCraft** | The vanilla world stays the default. The mod writes TFC's rock and leaves its soil alone. Springs, geysers, reservoirs and ores use TFC rock and ores, and TFC snow and ice melt around hot springs. TFC's own climate and soil water run instead of the mod's regional rain and soil water. |
| **Blueprint** | In worlds made with 0.12.0 or later, the mod finds its own world inside Blueprint's biome slices, so a volcano's ground biomes and other mods' TerraBlender biomes come through. With Blueprint or any other mod whose biome source leaves a spot with no biome, the nearest biome round it is taken instead of a crash. |
| **Distant Horizons** | Far terrain in the mod's world types is drawn from the mod's map without generating chunks (`distantHorizonsTerrain`): sea, rivers, lakes, snow, bare rock and forest cover, large volcanic cones and their aprons, and the named mountains' dark faces, with the far terrain lit. Volcanoes built later, summits blown off, chunks a quake moved and villages a pyroclastic current burnt are written to it again. Volcanic ash thickens DH's fog for a while. On a server, run `/dh pregen` once for the first far terrain. |
| **C2ME** | `reliefParallelFeatures` (AUTO) decorates Relief chunks in parallel on machines with 12 threads or more, and stays off when C2ME is installed. |
| **Chunky** | Surface work skipped during pregeneration (hot springs and the like) is finished once Chunky is done, or after 30 quiet seconds (`surfaceCatchupAuto`). |
| **Jurassic Reborn** | Fossils, amber and gypsum are placed by geology in the mod's world types. See [[Rocks, Ores and Fossils|Rocks-Ores-and-Fossils]]. |
| **Alex's Mobs** | Bald eagles, snow leopards, grizzly bears, crows, gazelles, elephants, shoebills and bison spawn in the mod's biomes. |

## Water

| mod | what happens |
|---|---|
| **Flowing Fluids** | Rivers are still drawn flowing. A river keeps a broken bank's hole filled, and poured water is soaked up level by level. Fissure lava is tracked and frozen. No film of water an eighth of a block thick is left in a hot spring after a quake, nor at block geysers, craters, cleared plants and leaves in a pyroclastic current. Known limit: water at the old place of a pool that moved, and in rift pits, stays. |
| **Embeddium** | Rivers are drawn flowing in its fluid renderer too. |
| **Create** | An open pipe end or hose pulley in a river draws plain water, and the river never runs dry. A pipe buried under the water table draws groundwater. Gas burners heat boilers and water wheels turn in dam spillways. The **Crankshaft**, set while crouching on a gas engine or a geothermal turbine, turns a Create shaft; it needs **Create 6 or later** and is left out with older Create. A Create millstone grinds tuff to pozzolana (see [[Geothermal Heating and Building|Geothermal-Heating-and-Building]]\|[[Geothermal Heating and Building|Geothermal-Heating-and-Building]]). |
| **Puddles & Floods** | Its puddles appear where the ground would hold water. Its floods only rise where water already stands. |
| **Serene Seasons** | Climate types (Mediterranean, monsoon, oceanic, continental, tropical) and rivers that rise and fall with the seasons (`seasonalRivers`). The mountains' snow line comes down and goes up with the season (`seasonalSnow`). Crops by a hot spring (`hotSpringGreenhouse`) or seen by a hot radiator (`heatingGreenhouse`) grow in winter. `seasonalHighWater` (off) spreads a river's seasonal high water over its banks. In a volcanic winter, snow builds up and water freezes, and the thaw follows Serene Seasons' settings. |
| **Streams Reflowing** | From 0.11.3 the world creation screen's World tab asks whose rivers a new world gets (`newWorldRivers` on a server). Streams Reflowing, the default: the mod keeps its big rivers and lakes, in its own running water, and Streams draws the streams and small lakes between them. FT's Geology: the mod's whole network, and Streams adds its streams beside it; set Streams' `generateStreams=false` to keep only the mod's. A world keeps what it was made with, so adding Streams to an older world changes none of its rivers. Where Streams' water runs into one of the mod's channels, the channel takes it back as its own water, and the two waters are drawn as one body where they meet. Streams' `underwaterFlora` 3 also grows seagrass in the mod's rivers (2 keeps it to Streams' own water), and `allWaterBanks` 1 or 2 and `bankFeatures` 3 dress the mod's banks too (0 and 2 keep Streams to its own water). The first area generates more slowly while Streams plans its watersheds. |
| **Immersive Weathering, The Roads More Travelled** | Their soils and paths are read as ground: droughts and rain work on them too, and quakes do not treat paths as buildings. Immersive Weathering's lightning no longer turns rock into magma and lava; `/geology fixlightning` cleans up old ones. |

## Power and tech

| mod | what happens |
|---|---|
| **Electrodynamics** | 120 V out of the turbine, gas engine and thermoelectric generator; 120 V into the pump and gas machines, with higher voltages refused. |
| **Create Diesel Generators** | Its pump finds oil only over the mod's oil fields, and its distillery takes the mod's crude oil. |
| **Create Crafts & Additions** | The crankshaft's FE to SU rate matches its electric motor. |
| **Pollution of the Realms, Create Big Cannons, HBM, Mekanism** | Their masks filter the mod's poison gases. Gas-fired furnaces give off no Pollution of the Realms smoke. |
| **Ore mods** (All The Ores, Immersive Engineering, Mekanism, Thermal...) | One ore per metal, and optional geological placement. |
| **GregTech** | Its veins take the mod's rocks for stone, and its ores are left out of `unifyOres`. |

## Player comfort

| mod | what happens |
|---|---|
| **Tough As Nails** | Sea water is dirty water, the gas heater warms you, a hot spring's hidden lava counts as heat, and you only get wet where it actually rains. A room of volcanic stone pulls its temperature one step towards neutral (`tanStoneHouse`), a hot radiator in a closed room warms you (`heatingToughAsNails`), geysers, hot springs and steam vents warm you near them (`tanGeothermalWarmth`), and a volcanic winter chills you (`tanVolcanicWinter`). Its thermometer shows each one. See [[Geothermal Heating and Building|Geothermal-Heating-and-Building]]\|[[Geothermal Heating and Building|Geothermal-Heating-and-Building]]. |
| **Thin Air** | In the Relief and Tall worlds, height is scaled so the air thins where it would in a normal world. |
| **Oculus** (shaders) | Shader packs draw the rain themselves and read the local rain. River water counts as the pack's water (waves, reflections). Eruptions were tried with iterationT and Complementary: ash, pyroclastic current and column sit right on Distant Horizons terrain. Known limits: under shaders an eruption's lightning lights only the game's own terrain, and Complementary paints far ash puffs in its own fog colour. For bug reports, the client command `/ftsdebug ash <mask>` turns the eruption's sky layers off one by one. |
| **Dynamic Trees** | Strong shaking fells trees whole (`shakingFellsTrees`), and trees move with the ground. |
| **Building mods** (Chisel, Rechiseled, Chipped, Macaw's, Create Deco, Framed Blocks, Handcrafted, Builders Delight...) | Their blocks count as buildings in quakes (`buildingMods`). |
| **Spelunkery** | Rock salt is no longer taken for a building and shaken loose. Vanilla's ores go into the mod's rocks too, in the rock's own look (0.11.3). |

## Addons

- **FT's Geology: Feel the Nature** adds rain and wind sounds and plant cover.

See also: [[FAQ]], [[For Addon Makers]].
