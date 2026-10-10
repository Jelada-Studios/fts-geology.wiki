The mod has a small, stable API for addons: `com.jeladastudios.ftsgeology.api.FtsGeologyApi`, currently `VERSION = 2`. Nothing from version 1 changed. Check `FtsGeologyApi.VERSION >= 2` before using the newer calls. Every method has Javadoc in the jar.

## Reading the world (server)

| call | gives |
|---|---|
| `isGeologyWorld(level)` | whether the level uses the mod's world type |
| `worldgenRevision(level)` | which terrain revision the world was made with |
| `role(level, x, z)`, `belt(level, x, y, z)` | the plate role and the altitude zone of a place |
| `treeLine`, `snowLine` | the heights of the tree line and snow line there |
| `waterTableDepth` | depth to the groundwater |
| `surfaceRock`, `soil` | the rock under a place and its soil type |
| `plumeStrength` | how strongly a hot spot lifts the place |
| `nearVolcano`, `nearActiveVent` | volcanoes and live vents nearby; `nearVolcano` is safe during world generation |
| `river(x, z, within)`, `riverSunk(...)` | the nearest river and whether it runs underground there |
| `weatherActive`, `windAt`, `rainAt`, `gustAt` | the regional weather |

`Level.isRaining()` and `isThundering()` answer for the place being ticked, so code that ticks an entity or block entity gets local weather without any API call.

## Client

`FtsGeologyApi.Client` gives `active()`, `rain(partialTick)`, `rainComing()`, `thunder(partialTick)`, `windX()`, `windZ()`, `fog()`, `gust(partialTick)` and `precipitation()`. The mod plays no rain or wind sound of its own; vanilla's `minecraft:weather.rain` sounds can be muted by ID.

## River hydraulics (for water mods)

- `channel(level, x, z, within[, waitMs])` answers `PRESENT`, `ABSENT` or `NOT_READY`. A present channel gives the distance, half width, water level, bed, flow direction, lake (id, level, outlet, area, own discharge), whether it is a head or sinks, long-term discharge (m³/s), catchment, and the seasonal and storm factors. No field is ever NaN. It never waits on the server thread.
- `sources(level, chunkX, chunkZ)` lists where water enters a chunk: `HEAD`, `LAKE_OUTLET`, `LATERAL`, `SINK` and `RESURGENCE`, with a link id joining a sink to its cave outlet.
- `forcing(level, chunkX, chunkZ)` gives the runoff, open water, leakage and well drawdown of each cell, and the season and storm factors.
- `registerHydraulics(level, hydraulics)` hands river water to your mod. The mod then steps back from repairing rivers, spills, floods, seasonal swelling, filling reservoirs, drying streams, falling lakes and fissure water. A weak dam still breaks.
- `isFloodWater`, `isRiverWater`, `flowing`.
- Client: `Client.registerSurface` and `Client.registerFlow` let foam, particles and flow drawing follow your water surface. Flows are in blocks per second.

## Events (Forge bus)

- `GeologySurfacePaintedEvent`: a chunk's ground was laid (server; it can come from a world generation thread).
- `RiverBlocksChangedEvent`: river blocks changed because of a quake, fissure, sinkhole, collapse or receding flood.
- `FloodEvent`, `DroughtEvent`.
- `ThunderHeardEvent` (client).

## Data pack hooks

- Density function: `fts_geology:plate`.
- Surface rules: `fts_geology:lithology`, `fts_geology:rift_axis`, `fts_geology:column_test`.
- Biome modifier: `fts_geology:optional_spawns`.
- Block tags: `fts_geology:built` (counts as a building in quakes), `natural_ground`, `mulch`, `turns_to_mud`, `gas_permeable`, `ignition_sources`, `sparking_blocks`, `farmland`, `soil/*`.
- Item tags: `fts_geology:filtering_masks`, `biomass`.
- Entity tags: `fts_geology:above_snow_line`, `gas_immune`.

## Terrain revisions

Terrain changes only reach worlds made after them. Each world remembers the revision it was made with, so a new version never leaves seams in an old world. Read it with `worldgenRevision(level)` if your addon needs to match the terrain.

See also: [[Compatibility]].
