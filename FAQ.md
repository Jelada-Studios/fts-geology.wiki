**Will my old world change?**
Its terrain will not. A world keeps generating the terrain of the version it was made with, even in chunks you have not seen yet, so no seams appear at the edge of explored ground (0.11.3 worlds are at terrain revision 24, this release at 91). The Relief world, Yellowstone and the terrain fixes of this release only come with a new world. Quakes, volcanoes, hot springs, weather and instruments work in your old world as they do in a new one. Your config file keeps the values it already has: a setting whose default changed in this release keeps its old value until you change it. The first time an operator joins, the mod says so once.

**I updated the mod and my world looks the same. Did it work?**
Yes. See the answer above: the new terrain needs a new world.

**Which world type should I pick?**
**FT's Geology (Relief)**, the default: 960 blocks high at 10 m to a block, with Yellowstone and with Everest, K2 and the Matterhorn. **FT's Geology** keeps the normal height at 25 m to a block, for packs that need it. **FT's Geology (Tall)** is the older tall world, kept for worlds made with it.

**Can I use it with Terralith?**
Yes. Relief stays the default and Terralith's biomes grow on its terrain, except on Yellowstone's plateau.

**I have Tectonic or TerraFirmaCraft, and my new world looks vanilla.**
With Tectonic or TerraFirmaCraft installed, the vanilla world stays the default. Pick **FT's Geology (Relief)** under World Type when you create the world.

**Does it work on a server?**
Yes. The mod is needed on the server and on every client, with the same jar. A new dedicated server makes a Relief world when `server.properties` has no `level-type` or has `minecraft:normal`. Every `/geology` command is for operators, except `/geology report` and `/geology repair`. Each world has its own config in `serverconfig/`. See [[Getting Started]].

**How do I make earthquakes and other disasters happen less?**
In the world's `serverconfig/fts_geology.toml`:
- `quakeRecurrenceDays` (16): how often the faults break. Higher is rarer: twice the value, half as many large quakes.
- `smallQuakeRate` (0.5): how many small quakes come between them. 0 leaves only the large ones.
- `quakesEnabled`: off, there are no earthquakes at all.
- `volcanoEruptions`: off, every volcano sleeps for good, the ones already in the world too.
- `volcanoDormantMinTicks` and `volcanoDormantMaxTicks` (12000 and 36000, 10 to 30 minutes): the quiet time between a volcano's eruptions. Raise them for rarer eruptions.
- Yellowstone's supereruption and the Plinian eruptions are already off (`yellowstoneEruptions`, `stratoPlinianChance`).

The defaults were halved in this release (`quakeRecurrenceDays` 8 to 16, `smallQuakeRate` 1 to 0.5). A config file that already exists keeps its old values, so an older world still has the old rates until you change them. See [[Earthquakes]] and [[Volcanoes]].

**Will earthquakes wreck my base?**
They can, if you build on or near a plate boundary. Use the fault compass to see how far the nearest boundary is. Give your buildings foundations, and build with stone, brick or concrete rather than cobblestone or sand. A building set on Seismic Isolators is not shaken down. Server owners can lower `shakingDamage` or turn off `quakesBreakBuilds`. See [[Earthquakes]].

**Is it heavy?**
- Shaders and Distant Horizons are optional. The mod works without them.
- On a slow machine, pick the **Performance** preset on the client's Eruptions page (Mods, FT's Geology, Config, Eruptions). The eruption cloud keeps to a time budget (`eruptionCloudBudget`) and is drawn smaller when it goes over it.
- River foam and the leaves drifting on rivers can be turned off in the client config (`riverFoam`, `riverDebris`).
- On a server, pregeneration no longer runs out of memory or stalls on the mod's gases and puddles.

**My grass never dries out in a drought.**
That part is off by default. Turn on `soilWaterChangesGround` in the server config. See [[Water and Soil]].

**I built water over rock over lava and nothing happened.**
Player-built geysers are off by default. Turn on `emergentEnabled`, and be aware that with `emergentDestructive` (on by default) the eruption can blow up what is around it.

**Yellowstone never erupts.**
Its supereruption is off in this release (`yellowstoneEruptions = false`). Turned on, it erupts once in a world. Operators can play it with a command. See [[Yellowstone]].

**There is no rain sound.**
The mod plays vanilla's rain sound where it rains. Recorded rain and wind come with the **FT's Geology: Feel the Nature** addon. If sounds cut out in a big modpack, the mod already raises the sound stream limit to 16 (`soundStreams`, client config).

**Do shaders work?**
Yes, with Oculus; tried with iterationT and Complementary. Shader packs draw the rain themselves and treat river water as water. Known limits: under shaders an eruption's lightning lights only the game's own terrain, and Complementary paints far ash puffs in its own fog colour.

**Does it work with Distant Horizons?**
Yes. In the mod's world types, Distant Horizons draws far terrain straight from the mod's map, without generating chunks (`distantHorizonsTerrain`). On a server, run `/dh pregen` once for the first far terrain.

**Does it work with TerraFirmaCraft?**
Yes. The mod uses TFC's rock and ores, and leaves the climate and soil water to TFC. With TFC installed the vanilla world stays the default.

**Is there a NeoForge version?**
Yes, 0.11.x for NeoForge 1.21.1. 0.12.0-beta.1 is Forge 1.20.1 only; a NeoForge port follows later.

**Something froze or broke. What do I send?**
Open an issue on GitHub with your log (`logs/latest.log`), your mod list and, if the server froze, `logs/fts_geology_stall.txt`.

See also: [[Getting Started]], [[Compatibility]], [[Changelog 0.12|Changelog-0.12]].
