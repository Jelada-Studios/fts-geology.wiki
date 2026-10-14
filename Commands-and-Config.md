## Commands

Every mod command needs operator level 2 (cheats on in single player). Players have no mod commands; they read the world with instruments.

### Reading the ground

| command | what it does |
|---|---|
| `/geology plate` | the plate and boundary here |
| `/geology suitability` | volcano, geyser and spring scores here, with reasons |
| `/geology column` | the section from the surface to bedrock, deposits and the water table |
| `/geology slope` | what holds the slope here: its fall, the wall at its foot, anchors, drains, trees, and the chance of sliding left |
| `/geology water` | soil water, surface water, groundwater, well drawdown, settling |
| `/geology map [blocksPerPixel]` | a filled map of plates and faults |
| `/geology terrain here` | the generator's ground here, the tree line and the snow line |
| `/geology terrain trace` | the nearest traced river |
| `/geology storms`, `storms climate` | the weather here; the yearly rain and its seasons |
| `/geology gas info [pos]`, `gas sum <radius>` | the air here; all gas nearby |

### Finding things

| command | what it finds |
|---|---|
| `/geology find <setting> [tp]` | the nearest `subduction`, `rift`, `collision`, `transform`, `hotspot`, `tube` (lava tube), `valley`, `sinkhole`, `swallowhole`, `everest`, `k2`, `matterhorn`, `oil`, `fossils`, `hydrogen`, `porphyry` or `reef` (large ore bodies, from 0.11.3) |
| `/geology field [type] [tp]` | the nearest large volcano: `strato`, `shield`, `fissure`, `caldera`, `island`, `flooded`, `eroded`, `atoll`, `guyot`, `active`, `dormant`, `extinct` |

`/locate biome` works in the mod's world types too.

### Making things happen

| command | what it does |
|---|---|
| `/geology quake [type [magnitude]]` | a quake where you stand |
| `/geology quake tremor <magnitude> [depthKm]` | a small quake that does not break the ground |
| `/geology quake aftershocks [clear]`, `quake cancel` | pending aftershocks; stop quakes |
| `/geology place <geyser\|hotspring\|volcano\|strato\|shield\|fissure\|caldera> [medium\|stage]` | builds one here, skipping the suitability check |
| `/geology fissure start\|here [unrest]`, `next`, `info`, `tp`, `stop` | a fissure eruption at the nearest rift or right here |
| `/geology storms spawn <strength> [radius]` | a storm over you for a game day (0 clears) |
| `/geology storms wind <speed> <toward>` | holds the wind for a game day |
| `/geology water weather dry\|wet <days> [radius]` | plays a drought or a wet spell fast |
| `/geology gas add\|fill\|ignite\|clear\|tap\|flames` | gas into the air, set it off, clear it, tap a gas cap, list flames |
| `/geology oil spend <share>` | drains the oil field below |
| `/geology station open\|view\|rename` | the station network |
| `/geology deepgen [radius]` | rebuilds the deep geology around you |
| `/geology built mark\|clear\|count <from> <to>` | counts a box as a player's build, or no longer; for builds pasted in with a schematic or WorldEdit, or set with `/fill`, which quakes would otherwise treat as natural ground |
| `/geology fillvoids [radius]` | closes small holes left by a removed mod |
| `/geology fixlightning [radius]` | turns Immersive Weathering's lightning magma back to rock |
| `/hydrogeyser spawn [magnitude]`, `/hydrogeyser debug` | a geyser under you; the nearest geyser core's state |

`/weather rain|thunder|clear` works with regional rain: it brings a storm over the players or clears the sky.

## Config files

| file | side | what |
|---|---|---|
| `<world>/serverconfig/fts_geology.toml` (Forge), `config/fts_geology.toml` (NeoForge) | server, sent to clients | almost everything |
| `<world>/serverconfig/fts_geology-gases.toml` (Forge), `config/fts_geology-gases.toml` (NeoForge) | server | the gas simulation |
| `config/fts_geology-client.toml` | client | clouds, rain slant, river foam, sound streams |

Your own settings (river foam, leaves on the rivers, storm clouds, overcast sky under shaders) can also be switched in game, from the mod list's **Config** button (from 0.11.3).

On Forge each world keeps its own server config. On NeoForge the server config is shared by all worlds; a copy in a world's `serverconfig/` folder overrides it for that world. On Forge, to give every new world your settings, put a copy in `defaultconfigs/`. A world made with an older version keeps its old values when new defaults come in.

### Settings worth knowing

| setting | default | what it does |
|---|---|---|
| `soilWaterChangesGround` | **off** | droughts kill grass, rain-fed fields, soil soaks up poured water |
| `emergentEnabled` | **off** | player-built geysers |
| `quakesEnabled` | on | earthquakes at all |
| `quakeAmbientInterval` | 1200 | 0 stops the world's own quakes; commands still work |
| `quakesBreakBuilds` | on | the ground moving along a fault takes builds with it |
| `shakingDamage` | 1.0 | how hard shaking hits buildings |
| `quakeInfoNeedsInstrument` | on | magnitude and place only near an instrument |
| `quakeMessagesInChat` | off | quake messages in chat instead of the hotbar |
| `pyroclasticFlows` | 1 | flows per eruption; 0 turns them off |
| `volcanoEruptions` | on | off, volcanoes never erupt (from 0.11.2) |
| `volcanoLavaCoolSeconds` | 3 | how long a lava flow runs before its front freezes; higher for longer flows (from 0.11.2) |
| `slopeSupport` | on | retaining walls, anchors, drains and trees hold slopes against landslides (from 0.11.2) |
| `layerThickness`, `layerTilt`, `plutons`, `dikes`, `contactWander` | 1 | how the rock layers are laid; new chunks only (from 0.11.2) |
| `regionalRain` | on | storms instead of world-wide rain |
| `rivers` | on | the river network (set before making the world) |
| `unifyOres` | on | one ore per metal |
| `geologicalModOres` | off | other mods' ores in their geological homes |
| `oreOutcrops` | on | large ore bodies at the surface, with their float (new worlds from 0.11.3) |
| `rockOres` | on | vanilla's ores in the mod's rocks take the rock's look (new chunks from 0.11.3) |
| `coalWhereItForms` | on | coal keeps to the sedimentary basins; slate outside them (new chunks from 0.11.3) |
| `riverWater` | on | off, the channels are cut but left dry, for a mod that runs water of its own (new chunks from 0.11.3) |
| `newWorldRivers` | STREAMS | with Streams Reflowing installed, whose rivers a new world on a dedicated server gets: `STREAMS` or `OURS` (from 0.11.3) |
| `distantHorizonsTerrain` | on | Distant Horizons far terrain from the plate model |
| `tickBudgetMs` | 5 | the time per tick quakes, weathering and volcanoes may use |
| `gases` (gases file) | on | the whole gas simulation |

### Only the terrain

Want the plates, mountains, rivers and rock layers without the events? Put this in `defaultconfigs/fts_geology.toml`
before making the world (on NeoForge, in `config/fts_geology.toml`); keys you leave out keep their defaults:

```toml
[quakes]
	quakesEnabled = false
[volcano]
	volcanoEruptions = false
	fissureEruptions = false
	volcanicGas = false
[worldgen]
	chamberSpawnChance = 0.0
[hotsprings]
	hotSpringSpawnChance = 0.0
[placement]
	petroleumFields = false
```

and in `fts_geology-gases.toml`:

```toml
[simulation]
	gases = false
```

That leaves no quakes, no eruptions, no gas, no geysers, no hot springs and no oil fields. The volcanoes stay as
sleeping mountains. To leave them out of new land too, add `largeVolcanoes = false`, `oceanVolcanoes = false` and
`volcanoSpawnChance = 0.0` under `[placement]`. The weather has its own switch, `regionalRain`.

Geothermal ground stays: sinter flats, fumaroles and mud pots are part of the land. They go only with
`hotspotsEnabled = false`, which also takes away the swelling a mantle plume raises.

In a test with one seed, these settings with the volcanoes left out changed nothing else: around a hot spot 0.24% of
the blocks differed, almost all of them the hot springs, their mats and the volcano's basalt.

## Performance

- Quakes, weathering, volcano work and retrogen share one time budget per tick.
- New ground is written while it generates, so loading new chunks costs the server tick little.
- Gas cells that do not change go to sleep.
- With Distant Horizons, far terrain is drawn without generating chunks.
- If the server stops ticking for 30 seconds, every thread's stack is written to `logs/fts_geology_stall.txt` (`stallReportSeconds`). Please attach it to a bug report.

See also: [[Getting Started]], [[FAQ]].
