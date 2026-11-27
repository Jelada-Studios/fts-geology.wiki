## Installing

Put the jar in your `mods` folder on Forge for Minecraft 1.20.1. Nothing else is needed. Optional mods are listed on [[Compatibility]].

0.12.0-beta.1 is for Forge 1.20.1 only. NeoForge 1.21.1 stays on 0.11.x for now; a port follows later.

The server and every player need the same jar.

## Your world

Once the mod is installed, the Create World screen picks **FT's Geology (Relief)** for a new world:

- 960 blocks tall, from Y -64 to 896, with the sea at Y 63;
- one block is 10 m across and 10 m high, so the land is wider as well as taller;
- the ceiling stands at about 8,300 m;
- mountain belts tiled from pieces of real ranges, rifts, rivers and lakes, volcanoes, and one Yellowstone (see [[Yellowstone]]);
- a spawn point that falls in the sea is moved to the nearest dry, level ground.

![A wooded plain and a river below a mountain](images/wooded-plain.jpg)

The other types stay in the list under **World Type**; the type button says what each one is:

- **FT's Geology**: the plate model at vanilla's height (Y -64 to 320), 25 m to a block, for packs that need the normal height;
- **FT's Geology (Tall)**: the older tall world from before the relief terrain, kept for worlds made with it.

Everest, K2 and the Matterhorn appear only in the Relief and Tall worlds. Yellowstone is only in the Relief world.

The client setting `reliefByDefault` (on) is what picks Relief. Turn it off to start on vanilla's Default again.

<!-- image: world-type.png -->

**With Terralith** Relief stays the default and Terralith's biomes grow on its terrain. Biomes O' Plenty and other TerraBlender mods work the same way.

**With Tectonic or TerraFirmaCraft** the vanilla world stays the default. Pick **FT's Geology (Relief)** under World Type if you want it.

## Dedicated servers

A dedicated server makes a Relief world too, when the world has not been made yet and `server.properties` has:

- no `level-type` line, or
- `level-type=minecraft:normal`, the value a hosting panel writes.

A world already made keeps its own type, and a type written out on purpose is kept. To ask for Relief by name, use `level-type=fts_geology:geology_relief`. With Tectonic or TerraFirmaCraft installed the server keeps vanilla's default.

## Old worlds

The terrain (mountains, rivers, lakes, coasts, Yellowstone) needs a new world. A world made with an older version of the mod keeps generating its own version's terrain in new chunks, so no seam appears at the edge of explored ground. In an old world, or with another world type:

- earthquakes, volcanoes, hot springs, weather, gases and instruments all work, as in this version;
- rock layers, springs and other features are worked into chunks as they load, without touching anything a player built.

The first time an operator joins an older world, they get a one-time message about this (`olderWorldNotice`). A config file that already exists keeps its old values; see [[FAQ]].

## Eruption settings

How eruptions are drawn is set on the client, under **Mods**, **FT's Geology**, **Config**, **Eruptions**. You can also bind a key to it in Controls ("Eruption settings", unbound at first). The first eruption you see tells you where the page is, in one grey line.

Three presets set the four settings under them together:

| preset | small eruptions | cloud quality | budget | particle distance |
|---|---|---|---|---|
| Performance | particles | LOW | 2 ms | 0.5 |
| Balanced (default) | particles | MEDIUM | 4 ms | 1 |
| Quality | shaded cloud | HIGH | 8 ms | 1.5 |

The settings behind them, in `fts_geology-client.toml`: `smallEruptionClouds`, `eruptionCloudQuality` (LOW, MEDIUM, HIGH or ULTRA), `eruptionCloudBudget` (milliseconds a frame the cloud may take) and `eruptionDetailDistance` (0.25 to 2). `eruptionClouds` turns the clouds and their lightning off.

## First things to make

| item | recipe |
|---|---|
| Geologist's Hammer | 2 iron ingots, 2 sticks |
| Fault Compass | 4 copper ingots around an amethyst shard |
| Geological Field Guide | book + copper ingot |

Every other recipe shows in the recipe book once you hold one of its ingredients.

Good first steps:

1. Read the field guide. Its first chapters explain what you see around you.
2. Use the fault compass to find out which plate you are on and how far the nearest boundary is.
3. Right-click rock with the hammer to see what it is and what lies under it.

<!-- image: field-guide.png -->

## For server owners

- Every `/geology` and `/hydrogeyser` command needs operator level 2, except `/geology report` and `/geology repair`, which every player may use. Players get their information from instruments.
- Settings live in each world's `serverconfig/fts_geology.toml` (put a copy in `defaultconfigs/` to use it for every new world). See [[Commands and Config]].

## Off by default

These are off in this release. Turn them on in `fts_geology.toml`:

| setting | what it does when on |
|---|---|
| `yellowstoneEruptions` | Yellowstone erupts once of its own accord, between game days 60 and 200. See [[Yellowstone]]. |
| `stratoPlinianChance` (0) | that share of a large stratovolcano's wakings is a Plinian eruption; 0.03 is about one in thirty. See [[Volcanoes]]. |
| `serverReports` | the server writes a report every ten minutes, and `/geology report` saves one. |
| `soilWaterChangesGround` | droughts kill grass back and soil soaks up poured water (see [[Water and Soil]]). |
| `emergentEnabled` | player-built geysers (see [[Hot Springs and Geysers]]). |
| `riverFloods`, `rainPondsInHollows` | rivers flood and rain fills hollows (see [[Water and Soil]]). |
| `seasonalHighWater` | with Serene Seasons, a river's seasonal high water spreads over its banks. |

Both eruptions can also be played with a command while their setting is off; see [[Yellowstone]] and [[Volcanoes]].

See also: [[Plates and Terrain]], [[Instruments and Stations]], [[FAQ]].
