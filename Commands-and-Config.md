## Commands

Every mod command needs operator level 2 (cheats on in single player). Players have no mod commands; they read the world with instruments.

### Reading the ground

| command | what it does |
|---|---|
| `/geology plate` | the plate and boundary here |
| `/geology suitability` | volcano, geyser and spring scores here, with reasons |
| `/geology column` | the section from the surface to bedrock, deposits and the water table |
| `/geology water` | soil water, surface water, groundwater, well drawdown, settling |
| `/geology map [blocksPerPixel]` | a filled map of plates and faults |
| `/geology terrain here` | the generator's ground here, the tree line and the snow line |
| `/geology terrain trace` | the nearest traced river |
| `/geology storms`, `storms climate` | the weather here; the yearly rain and its seasons |
| `/geology gas info [pos]`, `gas sum <radius>` | the air here; all gas nearby |

### Finding things

| command | what it finds |
|---|---|
| `/geology find <setting> [tp]` | the nearest `subduction`, `rift`, `collision`, `transform`, `hotspot`, `tube` (lava tube), `valley`, `sinkhole`, `swallowhole`, `everest`, `k2`, `matterhorn`, `oil`, `fossils` or `hydrogen` |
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
| `/geology fillvoids [radius]` | closes small holes left by a removed mod |
| `/geology fixlightning [radius]` | turns Immersive Weathering's lightning magma back to rock |
| `/hydrogeyser spawn [magnitude]`, `/hydrogeyser debug` | a geyser under you; the nearest geyser core's state |

`/weather rain|thunder|clear` works with regional rain: it brings a storm over the players or clears the sky.

## Config files

| file | side | what |
|---|---|---|
| `<world>/serverconfig/fts_geology.toml` | server, sent to clients | almost everything |
| `<world>/serverconfig/fts_geology-gases.toml` | server | the gas simulation |
| `config/fts_geology-client.toml` | client | clouds, rain slant, river foam, sound streams |

Each world keeps its own server config. To give every new world your settings, put a copy in `defaultconfigs/`. A world made with an older version keeps its old values when new defaults come in.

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
| `regionalRain` | on | storms instead of world-wide rain |
| `rivers` | on | the river network (set before making the world) |
| `unifyOres` | on | one ore per metal |
| `geologicalModOres` | off | other mods' ores in their geological homes |
| `distantHorizonsTerrain` | on | Distant Horizons far terrain from the plate model |
| `tickBudgetMs` | 5 | the time per tick quakes, weathering and volcanoes may use |
| `gases` (gases file) | on | the whole gas simulation |

## Performance

- Quakes, weathering, volcano work and retrogen share one time budget per tick.
- New ground is written while it generates, so loading new chunks costs the server tick little.
- Gas cells that do not change go to sleep.
- With Distant Horizons, far terrain is drawn without generating chunks.
- If the server stops ticking for 30 seconds, every thread's stack is written to `logs/fts_geology_stall.txt` (`stallReportSeconds`). Please attach it to a bug report.

See also: [[Getting Started]], [[FAQ]].
