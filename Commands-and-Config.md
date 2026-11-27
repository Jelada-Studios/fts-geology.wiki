This page covers 0.12.0-beta.1 (Forge 1.20.1). Every command and setting the mod has is listed here.

## Who may use the commands

- `/geology report` and `/geology repair` are for every player.
- Every other `/geology` command and `/hydrogeyser` needs permission level 2: an operator, or cheats on in single player.
- `/ftsdebug` is a client command. It runs on your own game and needs no permission.

Players without operator rights read the world with the instruments: hammer, compass, thermometer, seismograph,
core drill and the rest (see [[Instruments and Stations]]).

Replies to operators' commands are echoed to the other operators, as vanilla's are.

## Commands

### Reading the ground

| command | what it does |
|---|---|
| `/geology plate` | the plate and boundary here |
| `/geology suitability` | volcano, geyser and spring scores here, with reasons |
| `/geology column` | the section from the surface to bedrock, deposits and the water table |
| `/geology soil` | a soil sample of the ground here, as the hammer takes it |
| `/geology magma [x z]` | the magma body under here, or under a column you name |
| `/geology slope` | what holds the slope here: its fall, the wall at its foot, anchors, drains, trees, and the chance of sliding left |
| `/geology water` | soil water, surface water, groundwater, well drawdown, settling |
| `/geology map [blocksPerPixel]` | a filled map item of plates and faults (1 to 20000 blocks a pixel) |
| `/geology map chat [blocksPerCell]` | the same map as text in chat (16 to 20000 blocks a cell) |
| `/geology terrain here` | the generator's ground here, the tree line and the snow line |
| `/geology terrain snow` | the season's snow line here (with Serene Seasons) |
| `/geology terrain trace` | the nearest traced river |
| `/geology storms` | the storms round here |
| `/geology storms climate` | the yearly rain here, its seasons and the rivers' seasonal stage |
| `/geology gas info [pos]` | the air here or at a block |
| `/geology gas sum <radius>` | all gas within a radius (1 to 256) |
| `/geology gas view`, `gas flames`, `gas stats` | gas cells round you, burning flames, the simulation's counts |
| `/geology station read <pos>` | a station terminal read as text: the instruments it finds and what they read |
| `/geology tan [player]` | what Tough As Nails makes of the room round you or a player: stone house, radiators, geothermal warmth |
| `/geology heating` | heat exchangers and hot radiators loaded in this dimension |
| `/geology fertile` | whether volcanic and alluvial soil give extra ticks, with their totals |
| `/geology ashveil` | the ash veil over this dimension, if any |
| `/geology winter` | the volcanic winter, if one runs |
| `/geology bombscars` | how many bomb craters this dimension keeps and how far they have healed |

### Finding things

| command | what it finds |
|---|---|
| `/geology find <place> [tp]` | the nearest `subduction`, `rift`, `collision`, `transform`, `hotspot`, `tube` (lava tube), `valley`, `everest`, `k2`, `matterhorn`, `yellowstone`, `hotcrust`, `sinkhole`, `swallowhole`, `oil`, `fossils`, `hydrogen`, `porphyry` or `reef` |
| `/geology field [type] [tp]` | the nearest large volcano: `strato`, `shield`, `fissure`, `caldera`, `island`, `flooded`, `eroded`, `atoll`, `guyot`, `active`, `dormant`, `extinct` |
| `/geology yellowstone` | where this world's Yellowstone is |

With `tp` you are taken there. `/locate biome` works in the mod's world types too.

### Making things happen

| command | what it does |
|---|---|
| `/geology quake [type [magnitude]]` | a quake where you stand; `type` is `subduction`, `rift`, `collision` or `transform`, magnitude 1 to 9.5 |
| `/geology quake tremor <magnitude> [depthKm]` | a quake here that moves no ground (magnitude 1 to 9.5, depth 0.5 to 700 km) |
| `/geology quake aftershocks [clear]` | pending aftershocks; `clear` drops them |
| `/geology quake cancel` | stops running quakes and volcanoes being built |
| `/geology quake shelter <from> <to>` | a box the quakes leave alone, as an addon would set one |
| `/geology place <feature> [medium\|stage]` | builds one here, skipping the suitability check: `geyser`, `hotspring`, `giantpool`, `terraces`, `crater`, `volcano`, `strato`, `shield`, `fissure`, `caldera`; `medium` for a medium volcano, a stage 1 to 4 for a hot spring |
| `/geology fissure start [unrest]`, `fissure here [unrest]` | a fissure eruption at the nearest rift or hot spot, or right here; `unrest` in ticks (200 to 480000) |
| `/geology fissure next`, `info`, `tp [across up]`, `strike`, `stop` | move it to its next stage, read it, watch it, read the rift's strike, stop it |
| `/geology plinian [seconds]` | a Plinian eruption of the nearest large stratovolcano on land; its summit is blown off for good |
| `/geology plinian here [seconds]` | a Plinian eruption at the ground where you stand; the land there is not touched |
| `/geology plinian aftermath` | finishes the land of the nearest blown summit, for an eruption that ran with an older test jar |
| `/geology yellowstone erupt` | Yellowstone's supereruption at once, whatever `yellowstoneEruptions` says |
| `/geology yellowstone unrest <minutes>`, `unrest stop` | its unrest from now and the eruption that many minutes on (1 to 1440); `stop` calls it off |
| `/geology yellowstone status`, `here` | the unrest's stage; where you stand in the eruption's current |
| `/geology yellowstone fixpillars [radius]` | lets down pillars an older test jar left standing on the sunken caldera floor |
| `/geology caldera_preview [at <seconds>]` | the caldera eruption scene here, from the start or from a later moment (0 to 1800) |
| `/geology caldera_preview stop` | stops eruptions started by command, and Yellowstone's |
| `/geology ashveil clear` | ends the ash veil |
| `/geology winter start [years]`, `skip <days>`, `stop` | a volcanic winter (0.05 to 10 years), moved on, or ended |
| `/geology bombscars age <days>` | makes every bomb crater that many days older, to see them heal |
| `/geology bombs mark [size [seconds]]` | marks the ground you look at for a bomb to land on in the caldera scene, for filming |
| `/geology bombs place <x z> [size [seconds]]`, `list`, `remove <n>`, `clear` | the same at a column; the marks listed, one removed, all cleared |
| `/geology storms spawn <strength> [radius]` | a storm over you for a game day (strength 0 to 1, 0 clears; radius 50 to 4000, default 800) |
| `/geology storms wind <speed> <toward>` | holds the wind for a game day (blocks a second, toward a bearing: 0 east, 90 south) |
| `/geology storms air <humidity>` | sets the air's moisture round here, for trying the fog |
| `/geology water weather dry\|wet <days> [chunkRadius]` | plays a drought or a wet spell fast (1 to 60 days) |
| `/geology gas add <gas> <moles> [pos]`, `gas fill <gas> <percent> <radius>` | gas into the air |
| `/geology gas ignite [pos]`, `gas clear [radius]`, `gas tap`, `gas panel <pos>` | set it off, clear it (default 16), tap a gas cap, open a machine's panel |
| `/geology oil spend <share>` | drains the oil field below by a share (0 to 1) |
| `/geology station open <pos> [tab]`, `station view <via> <pos> [tab]`, `station rename <pos> <name>` | the station network |
| `/geology built mark\|clear\|count <from> <to>` | counts a box as a player's build, or no longer (at most 262,144 blocks); for builds pasted with a schematic or WorldEdit, or set with `/fill`, which quakes would otherwise take for natural ground |
| `/geology surface catchup [status\|stop]` | finishes surface work skipped in pregeneration (hot springs and the like) |
| `/geology fertile run <passes>` | runs the extra soil ticks round you, for a test with nobody there |
| `/geology deepgen [chunkRadius]` | rebuilds the deep geology around you (0 to 8 chunks) |
| `/geology fillvoids [radius]` | closes small holes left by a removed mod (4 to 96, default 32) |
| `/geology fixlightning [radius]` | turns Immersive Weathering's lightning magma back to rock (8 to 256, default 64) |

`/weather rain|thunder|clear` works with regional rain: it brings a storm over the players or clears the sky.

A volcano's own Plinian eruption can be stopped only from the server console (`/geology caldera_preview stop`),
not by anyone in game, operators included.

### For every player

| command | what it does |
|---|---|
| `/geology report` | saves the server's report to `fts_geology_reports/` in your game folder; says so when `serverReports` is off. Once a minute for players who are not operators. From the console it names the report folder. |
| `/geology repair` | looks at the nearest large volcano and, if its summit was never finished, puts it right. Once in 10 seconds. The same check runs by itself when a player stands on such a volcano. |

### Geysers: /hydrogeyser

| command | what it does |
|---|---|
| `/hydrogeyser spawn [magnitude]` | a geyser core under you, magnitude 5 to 20; says the height of its vent and warns of another core within 24 blocks |
| `/hydrogeyser debug` | the state of the nearest geyser core within 128 blocks |

### Client: /ftsdebug

| command | what it does |
|---|---|
| `/ftsdebug ash <mask>` | turns the eruption's sky layers off one by one, by a bit mask (0 to 4095; 0 turns them all back on). For bug reports under shader packs. |

### Developer probes

`/geology terrain ...` (`column`, `seams`, `relief`, `dump`, `grid`, `rivers ...`, `biomes`, `plains`, `coal`,
`orebodies`, `ocean`, `fish`, `strike`, `density`, `pan`, `core`, `notebook` and a line probe `<dx> <dz> <length>`),
`/geology field seams` and `/geology debug ...` measure the generator without loading chunks. They are for testing
and bug reports, and some write only to the log.

## Config files

| file | where | side | what |
|---|---|---|---|
| `fts_geology.toml` | `<world>/serverconfig/` | server, sent to clients | almost everything |
| `fts_geology-gases.toml` | `<world>/serverconfig/` | server | the gas simulation |
| `fts_geology-client.toml` | `config/` | each player's own game | clouds, rain, river foam, geyser steam, eruption drawing, sound streams |

- On Forge each world keeps its own server config. It is written when the world first loads.
- To give every new world your settings, put a copy of `fts_geology.toml` (and `fts_geology-gases.toml`) in the
  instance's `defaultconfigs/` folder before making the world. Keys you leave out keep their defaults.
- **A file that already exists keeps its old values.** New settings are added with their defaults, but a value you, or
  an older version, wrote stays. A world made with 0.11.x keeps, for example, `quakeRecurrenceDays = 8.0` and
  `riverFloods = true`; change them by hand for the 0.12 defaults (see [[Changelog 0.12|Changelog-0.12]]).
- Every value can be changed while the game runs. Ticks: 20 = 1 second.
- A file with every server setting, its comment and its range is in the repository as `fts_geology.toml.sample`.
- On NeoForge 1.21.1 (0.11.x; the 0.12 port follows) the server config is in `config/` and shared by all worlds; a
  copy in a world's `serverconfig/` folder overrides it for that world.

Your own settings can also be changed in game: Mods, FT's Geology, **Config** (river foam, leaves on the rivers,
storm clouds, overcast sky under shaders, geyser steam). Its **Eruptions** page, or a key you set in Controls
("Eruption settings", unbound at first), has three presets for how eruptions are drawn:

| preset | small eruptions | cloud quality | budget | particle distance |
|---|---|---|---|---|
| Performance | particles | LOW | 2 ms | 0.5 |
| Balanced (default) | particles | MEDIUM | 4 ms | 1 |
| Quality | shaded cloud | HIGH | 8 ms | 1.5 |

### Off by default in 0.12.0-beta.1

| setting | default | turned on |
|---|---|---|
| `yellowstoneEruptions` | false | Yellowstone erupts by itself once in a world |
| `stratoPlinianChance` | 0.0 | that share of large stratovolcano wakings is Plinian (0.03 is about one in thirty) |
| `serverReports` | false | the server keeps a report of how the mod runs |
| `emergentEnabled` | false | player-built geysers |
| `soilWaterChangesGround` | false | droughts kill grass, rain-fed fields, mud in hollows |
| `riverFloods`, `rainPondsInHollows`, `seasonalHighWater` | false | floods over the banks, ponds after rain, seasonal high water laid as water |
| `geologicalModOres` | false | other mods' ores in their geological homes |

## Server settings: fts_geology.toml

Defaults are as a new file writes them; ranges are in brackets.

### [volcano]: volcanoes and eruptions

| setting | default | what it does |
|---|---|---|
| `volcanoEruptions` | true | off, every volcano sleeps for good, old ones too; fissure eruptions stop as well |
| `volcanoDormantMinTicks`, `volcanoDormantMaxTicks` | 12000, 36000 | quiet time between eruptions (10 to 30 minutes) |
| `volcanoRumbleTicks` | 600 | warning phase of black smoke and rumble (30 s) |
| `volcanoEruptTicks` | 1200 | how long an eruption lasts before its style stretches it (1 minute) |
| `volcanoBombsPerEruption` | 40 [0-400] | bombs an eruption throws, roughly |
| `volcanoBombReach` | 1.0 [0.2-4] | how far bombs are thrown |
| `volcanoBombsMeltInLava` | true | a bomb landing in lava sinks into it |
| `largeSummitLoadsGround` | true | a large volcano's crater is finished on servers with a short view distance too |
| `volcanoLavaBudget` | 24 [0-400] | lava cells one eruption pours from the summit |
| `volcanoLavaCoolSeconds` | 3 [1-60] | how long a flow runs before its front freezes; raise with `volcanoEruptTicks` for longer flows |
| `volcanoReservoirRadius`, `volcanoCraterRadius` | 10, 3 | size of a small volcano's magma chamber and crater |
| `quakeTriggersEruptions` | true | a large quake can set off volcanoes round it |
| `quakeEruptionChance` | 0.6 | chance after a magnitude 9 at the epicentre; less for smaller and farther |
| `quakeEruptionDelayMinTicks`, `quakeEruptionDelayMaxTicks` | 1200, 6000 | time from the quake to the rumble |
| `dormantVolcanoQuietFactor` | 6.0 | how many times longer a dormant large volcano sleeps |
| `volcanoUnrest` | true | warning signs: quake swarms, swelling, warming springs, ash puffs, steam blasts |
| `volcanoUnrestTicks` | 3600 | how long before an eruption the unrest starts (3 minutes) |
| `fissureEruptions` | true | fissure eruptions on rifts and over hot spots |
| `fissureEruptionDays` | 30.0 | game days between them, on average, near a rift |
| `fissureUnrestTicks` | 24000 | swelling and swarm before the dike runs (a game day) |
| `fissureLava` | 8000 | most lava blocks one fissure eruption lays |
| `pyroclasticFlows` | 1 [0-8] | flows a stratovolcano or caldera eruption sends down; 0 turns them off |
| `pyroclasticFlowReach` | 1.0 [0.25-3] | how much a flow carries, and so how far it runs |
| `volcanicGas` | true | carbon dioxide in craters, vents and hollows |
| `volcanicAshfall` | true | eruptions lay ash downwind |
| `ashWeathering` | 0.2 [0-10] | how fast fallen ash wears away (0.2 a layer about every five days; 0 keeps it) |
| `ashfallBuriesCrops` | true | ash buries crops; under three layers farmland goes back to dirt |
| `ashLoadCollapsesRoofs` | true | ash piling on a roof can bring it down |
| `eruptionsFellTrees` | true | blast and currents lay trees down, bark gone, pointing away from the volcano |
| `eruptionsStartFires` | true | lava flows set the land alight |
| `volcanoPaintsBiome` | true | a large volcano's ground keeps its own biome (new worlds, the mod's world types) |
| `soilFromBedrock` | true | soil shows the rock it weathered from |
| `soilUnderGrass` | true | that soil lies under the turf, coloured by climate too |

### [volcano]: Yellowstone and Plinian eruptions

| setting | default | what it does |
|---|---|---|
| `yellowstoneEruptions` | **false** | Yellowstone erupts by itself, once in a world; off, only by command |
| `yellowstoneEruptionDaysMin`, `yellowstoneEruptionDaysMax` | 60.0, 200.0 | game days between which it erupts, drawn from the seed |
| `yellowstoneUnrestDays` | 2.0 [0.05-30] | days of quake swarms before it |
| `stratoPlinianChance` | **0.0** [0-1] | share of large stratovolcano wakings that are Plinian; a quarter as many in a rift |
| `stratoPlinianGapDays` | 3.0 | fewest game days between two natural Plinian eruptions |
| `stratoPlinianMinWorldDays` | 0.0 | fewest days a world has run, by its own clock, before one |
| `stratoPlinianReach` | 4000 [0-100000] | a volcano with nobody near may wake for one if a player is within this many blocks; 0, only volcanoes in loaded ground |
| `stratoPlinianUnrestMinutes` | 10.0 [0.5-240] | real minutes of signs before a Plinian eruption |
| `plinianBombAmount` | 1.0 [0-8] | bombs a Plinian eruption throws (1: about 650 that strike, 2,300 more only seen) |
| `plinianAftermath` | true | its effects are saved and finished where nobody saw them |
| `calderaPreviewImpacts` | true | the caldera eruption changes the world where it is loaded |
| `calderaBombAmount` | 2.0 [0-8] | bombs the caldera eruption throws (2: about 670 that strike, 2,400 more only seen) |
| `calderaBombScars` | true | each bomb leaves a crater with a glowing ball of rock |
| `calderaBombScarHealDays` | 4 [0-365] | days before the burnt ring heals; rim and floor 4 times, grass and ferns 10 times as long; 0 never |
| `calderaCurrentRazes` | ALL | what the current destroys: `ALL`, `STRUCTURES` (not players' builds) or `NONE` |
| `calderaRuins` | true | the foot of stone walls is left standing, broken |
| `calderaFarVillages` | true | far villages are loaded, burnt and let go as the current passes |
| `calderaShockBreaksBuilds` | false | the pressure wave strips glass, doors, fences and torches off builds |
| `calderaBackgroundWork` | 1.5 [0-20] | milliseconds a tick for finishing land nobody is at; 0 leaves it until a player goes there |
| `ashCasts`, `ashCastsOfPlayers` | true, true | what the current kills is left as a cast of ash; players too |
| `ashVeilThickDays`, `ashVeilThinDays` | 4, 25 | days of thick and thin ash veil after the caldera eruption |
| `volcanicWinterYears` | 3 [0-10] | game years of volcanic winter after Yellowstone; 0 turns it off |
| `volcanicWinterCooling` | 18.0 [0-25] | degrees colder at the caldera at its worst; 2.5 far off |
| `volcanicWinterDaysPerYear` | 96 | a year's length without Serene Seasons |
| `volcanicWinterCropSlowdown` | 0.09 [0-0.2] | how much the winter slows crops (37% at 7 degrees, never under 30%) |
| `volcanicWinterSnowSettles` | true | the winter's snow settles and water freezes; without Serene Seasons the mod clears it again |

### [hotsprings] and [steam]

| setting | default | what it does |
|---|---|---|
| `hotSpringSpawnChance` | 0.04 | per-chunk chance of a hot spring before tectonic suitability |
| `hotSpringRadius` | 4 [1-16] | radius over which a spring warms soakers and melts snow |
| `hotSpringRegen` | true | brief Regeneration while soaking |
| `hotSpringCure` | true | soak 30 seconds: five minutes of rest, once a game day |
| `hotSpringCooking` | true | raw food dropped in the pool cooks in half a minute |
| `hotSpringGreenhouse` | true | with Serene Seasons, watered crops within 8 blocks grow in winter |
| `travertineTerraceChance` | 0.0002 [0-1] | travertine terraces on limestone or marble slopes (new worlds) |
| `explosionCraterChance` | 0.2 [0-1] | old explosion craters in geothermal basins (new worlds) |
| `steamDamage` | true | geothermal steam scalds |
| `steamDamageScale` | 1.0 [0-4] | how much |
| `steamHurtsMobs` | true | mobs too |
| `hotCrustBreaks` | true | Yellowstone's hot crust gives way; crouch to cross it |
| `hotCrustChance` | 0.03 [0-0.5] | chance a tick it breaks under a walking player |
| `hotCrustScald` | true | the boiling mud under it scalds |
| `hotPoolScald` | false | reserved; does nothing yet |

### [cycle], [pressure], [emergent]: geysers

| setting | default | what it does |
|---|---|---|
| `geyserIntervalScale` | 1.0 [0.01-100] | scales natural geysers' cycle (small 20-45 min, medium 40-80, large 60-110) |
| `cooldownTicksMin`, `cooldownTicksMax` | 6000, 12000 | recharge of player-built and command-spawned cores, in seconds whatever the name says |
| `eruptionTicksPerMagnitude` | 200 | stretches the water phase; 400 doubles it |
| `waterSpoutMaxTicks` | 2400 | longest a geyser spouts water (2 minutes) |
| `coneBuildEruptions` | 1 | a cone ring every this many eruptions |
| `travertineEnabled`, `travertineDepositChance` | true, 0.35 | sinter terraces where erupted water pools |
| `ventLaunchesPlugs` | true | a blocked geyser throws its plug (up to six blocks; never bedrock, chests, turbines, doors, beds) |
| `ventBreaksObstructions` | true | a high-pressure eruption blasts through a deliberate cap |
| `explosionPower` | 1.5 [0-20] | explosion at the vent mouth |
| `emergentEnabled` | **false** | player-built water-over-rock-over-lava setups become geysers |
| `emergentDestructive` | true | those eruptions break blocks |

Technical: `rechargeIntakeFraction` 0.2, `chamberDrainIntervalTicks` 60, `chamberRefillIntervalTicks` 100;
`eruptionThreshold` 4000.0, `safeThreshold` 800.0, `crustErosionPressure` 2500.0, `ventForceBreachPressure` 6000.0,
`jetUpwardVelocity` 0.5, `jetBurstVelocity` 0.5, `jetBurstDecayTicks` 40, `onsetLaunchVelocity` 1.2,
`onsetWaterScatter` 6; `emergentScanIntervalTicks` 60, `emergentScanRadius` 10, `emergentMinWater` 4,
`emergentLavaDepth` 3, `emergentMinSpacing` 12, `emergentDestroyRadius` 0; in `[thermodynamics]`
`heatPerLavaNeighbor` 0.3, `ambientCoolingPerTick` 0.1, `boilingPointC` 100.0, `maxTemperatureC` 450.0,
`steamExpansionRatio` 1600.

### [worldgen] and [branching]

| setting | default | what it does |
|---|---|---|
| `chamberSpawnChance` | 0.03 | per-chunk chance of a geyser before tectonic suitability |
| `surfaceCatchupAuto` | true | surface work skipped in pregeneration is finished after 30 quiet seconds |
| `retrogenEnabled` | true | geology is added to chunks that existed before |
| `retrogenChunksPerTick` | 16 [1-256] | chunks given their geology per tick |
| `retrogenMaxY` | -30 | retrogen never touches blocks at or above this |
| `igniterDelayTicks` | 300 | Geyser Igniter delay (15 s) |
| `branchingVentsEnabled` | true | root-like side vents from geyser chambers |

Technical: `retrogenMinY` -60, `chamberTargetHeight` 5, `branchMaxCount` 10, `branchMaxLength` 24,
`branchCarveBudget` 320, `branchSplitChance` 0.12.

### [quakes]

| setting | default | what it does |
|---|---|---|
| `quakesEnabled` | true | earthquakes at all |
| `quakeAmbientInterval` | 1200 | 0 stops the world's own quakes; commands still work |
| `quakeRecurrenceDays` | 16.0 [0.01-1000] | how often faults break (8 before 0.12) |
| `smallQuakes` | true | small quakes, magnitude 2.5 to 5 |
| `smallQuakeRate` | 0.5 [0-50] | how many (1 before 0.12) |
| `inducedQuakes`, `inducedQuakeRate` | true, 1.0 | small quakes under producing oil fields |
| `quakeAftershocks` | true | aftershocks after a 5.5 and more; foreshocks before great quakes |
| `aftershockRate`, `aftershockMax`, `aftershockDays` | 1.0, 8, 3.0 | how many, the most, over how many days |
| `foreshockShare` | 0.3 | share of magnitude 7 and up with a foreshock |
| `quakesBreakBuilds` | true | the moving ground takes builds on the fault with it |
| `quakesBreakStructures` | true | villages and other world structures move as ground |
| `shakingLoosensBuilds` | true | shaking knocks loose blocks off buildings |
| `shakingDamage` | 1.0 [0-10] | how hard shaking is on buildings |
| `shakingFellsTrees` | true | with Dynamic Trees, strong shaking fells its trees |
| `buildingMods` | a list | mods whose blocks always count as built (`*` at the end takes every id that starts so) |
| `unsupportedBlocksFall`, `fallingIncludesPlayerBlocks` | true, true | what the quake left hanging comes down; players' blocks too |
| `quakeCaveCollapse`, `caveCollapseDepth` | true, 48 | strong quakes bring cave roofs down; how deep |
| `quakePreservesOres` | false | ore stays where it is when the ground moves |
| `quakeLiquefaction` | true | strong shaking liquefies loose wet ground |
| `quakeLandslides` | true | strong shaking brings down steep slopes |
| `rainLandslides`, `rainLandslideRate` | true, 1.0 | soaked slopes give way in heavy rain |
| `slopeSupport` | true | retaining walls, anchors, drains and trees hold slopes |
| `quakeRepairWaitSeconds` | 180 [30-1200] | longest wait before springs and rivers the ground moved are rebuilt |
| `quakeWarningTicks` | 200 | time from the quake's start to its waves leaving the rupture |
| `quakeMessagesInChat` | false | quake messages in chat as well as over the hotbar |
| `quakeInfoNeedsInstrument` | true | size and place only near a seismograph or terminal |
| `quakeFeltFloor` | 2.5 [1-3] | faintest shaking felt (Mercalli); 3 turns the faint ones off |
| `faintQuakesOnlyAtRest` | true | shaking under Mercalli III reaches only a player at rest |
| `quakeFeltRange`, `quakeDamageRange` | 4000, 6000 | farthest the shaking is felt, and loosens blocks |
| `tickBudgetMs` | 5 [1-40] | milliseconds a tick the whole mod may spend on the server thread |

Technical: `quakeBlocksPerTick` 400, `quakeLayeredApplication` true, `quakeMaxEdits` 1000000, `deepStructureBudget`
2200, `quakePendingLimit` 400000, `quakeMaxRupture` 1000, `quakeMaxFissureDepth` 15.

### [placement], [tectonics], [hotspots], [depth]

| setting | default | what it does |
|---|---|---|
| `tectonicPlacement` | true | geothermal features only where the plates put them |
| `geologyAtGeneration` | true | geology is written as a chunk generates |
| `reliefParallelFeatures` | AUTO | relief world: chunks that do not touch are decorated at once; AUTO on at 12 threads and more, off with C2ME; `ON`, `OFF` |
| `largeVolcanoes`, `largeVolcanoChance` | true, 1.0 | large volcanoes in new terrain; share of suitable sites |
| `oceanVolcanoes` | true | islands, atolls and guyots |
| `oceanTrailLength` | 6000.0 | a plume's track through the sea |
| `volcanoSpawnChance` | 0.006 | per-chunk chance of a small volcano |
| `petroleumFields`, `petroleumFieldChance` | true, 0.4 | oil and gas fields in basins |
| `oreGenesisEnabled` | true | ore where the geology makes it |
| `oreOutcrops` | true | large ore bodies at the surface (new chunks) |
| `rockOres` | true | vanilla's ores in the mod's rocks take the rock's look (new chunks) |
| `coalWhereItForms` | true | coal keeps to sedimentary basins (new chunks) |
| `fossilBeds` | true | with Jurassic Reborn, fossils laid by the geology |
| `deepStructureEnabled` | true | deep geology in worlds the mod did not make |
| `deepStructureSurfaceOutcrop`, `deepStructureSoilDepth` | true, 4 | it may reach daylight under the top 4 blocks |
| `oceanicRidgeEnabled` | true | mid-ocean ridges |
| `tectonicsEnabled` | true | the plate model at all |
| `plateScale`, `plateJitter`, `faultWidth` | 3000.0, 0.8, 220.0 | plate size, how ragged, width of a fault zone |
| `hotspotsEnabled` | true | mantle plumes, their swells and geothermal ground |
| `biomeAnchoring` | true | other mods' volcanic or geyser biomes count as hot spots |
| `metresPerBlock`, `metresPerBlockHorizontal` | 90.0, 25.0 | scale in worlds the mod did not make; its own types use 10 (Tall, Relief) or 25 |

Technical: `hotspotScale` 8500.0, `hotspotDensity` 0.18, `hotspotRadius` 700.0, `hotspotTrailLength` 2500.0,
`hotspotBasinScale` 320.0, `hotspotBasinDensity` 0.3, `hotspotFeatureBoost` 4.5.

### [hydrology]: rivers, water and weather

| setting | default | what it does |
|---|---|---|
| `rivers` | true | the river network (set before making the world) |
| `riverWater` | true | off, channels are cut but left dry, for a mod with its own water (new chunks) |
| `riversRefill` | true | rivers and lakes come back where they are lost |
| `riverSpills` | true | a river runs out through a gap in its bank |
| `newWorldRivers` | STREAMS | with Streams Reflowing, a dedicated server's new world: `STREAMS` or `OURS` |
| `karst` | true | sinkholes and swallow holes (set before making the world) |
| `regionalRain` | true | storms that drift, instead of world-wide rain |
| `rainAmount` | 1.0 [0-4] | how much rain |
| `rainStrength` | 1.0 [0.25-2] | how hard |
| `stormLength` | 1.0 [0.25-4] | how long storms last |
| `stormSize` | 1.0 [0.25-3] | how wide |
| `soilWater` | true | water in the ground is kept account of |
| `soilWaterTint` | true | grass browns in droughts, greens after rain |
| `soilWaterChangesGround` | **false** | droughts kill grass, rain-fed fields stay moist, mud in hollows |
| `puddles` | true | puddles where water cannot run off |
| `riverFloods` | **false** | rivers over their banks in heavy rain |
| `rainPondsInHollows` | **false** | ponds in closed hollows after rain |
| `seasonalRivers` | true | with Serene Seasons, rivers run high in their season |
| `seasonalHighWater` | **false** | that high water is laid as water over the banks |
| `seasonalSnow` | true | with Serene Seasons, the snow line moves with the season |
| `lakesFallInDroughts` | true | lakes go down a block in long droughts |
| `streamsDryUp` | true | streams over drawn-down ground run dry |
| `dams` | true | a walled river fills behind the wall; a thin wall leaks and breaks |
| `seaWaterSalty` | true | sea water waters no field; fields watered from the sea take salt |
| `waterLoadCollapsesCaves`, `sinkholeWarningDays` | true, 1.5 | cave roofs under new water, or drained karst, give way |
| `groundSubsidence` | 1.0 [0-5] | ground settles over drawn-down clay |
| `waterTableEnabled` | true | the groundwater model |
| `springRenewalEnabled` | true | a buried hot spring works its way back to the surface |
| `springStageOneDays`, `springStageTwoDays`, `springStageThreeDays` | 1.0, 5.0, 12.0 | days a growing spring takes per stage |
| `quakesOpenNewSprings`, `quakeSpringChance` | true, 0.06 | quakes can open a new hot spring |

Technical: `waterTableSubdual` 0.5, `waterTableDepthTemperate` 8, `waterTableDepthArid` 24, `waterTableDepthHumid` 3.

### [terrain]: the mod's world types

| setting | default | what it does |
|---|---|---|
| `oceanShare` | 0.4 | share of plates that are ocean |
| `terrainBeltFactor` | 2.5 | how far a mountain belt reaches from its boundary, in fault widths |
| `terrainUplift` | 140.0 | how high a collision lifts the ground |
| `demHeightScale` | 1.0 | height of the real ranges in the normal and tall worlds (not the relief world) |
| `lithology` | true | rock layers under the ground |
| `layerThickness`, `layerTilt`, `plutons`, `dikes`, `contactWander` | 1.0 each | how the rock layers are laid (new chunks only) |
| `steepRise`, `humidSteepRise` | 3, 4 | how steep a slope sheds its soil, dry and wet |
| `talusGreening`, `ledgeGreening` | 0.5, 1.0 | scree and ledges grown over in wet climates |
| `alluvialCropGrowth` | 1.5 [1-4] | crops on the alluvial plain |
| `volcanicCropGrowth` | 3.0 [1-4] | crops on volcanic soil (2 before 0.12) |
| `volcanicSoilExtraTicks` | true | extra random ticks for other mods' plants that grow on their own tick |
| `ashFertiliserChance` | 0.5 [0-1] | volcanic ash works as bone meal this often |

### [heating] and [materials]

| setting | default | what it does |
|---|---|---|
| `heatingEnabled` | true | geothermal heating at all |
| `heatingRadiatorsPerSource` | 4.0 [1-32] | radiators one full source keeps hot (a spring 2 to 4, an Old Faithful 6 to 12) |
| `heatingMaxPipeLength` | 64 [8-256] | blocks of pipe and radiators a network reaches |
| `heatingLossPer16Blocks` | 0.05 [0-0.5] | heat lost each 16 blocks of pipe |
| `heatingAmpleRatio` | 1.5 [1-4] | heat to spare at which radiators run hotter |
| `heatingMeltRadius` | 3 [0-8] | a hot radiator melts snow and ice this far |
| `heatingMeltSamples` | 12 | cells a radiator checks for snow every five seconds |
| `heatingWarmthReach` | 6 [2-16] | how far a radiator warms a room, and keeps crops |
| `heatingToughAsNails` | true | radiators warm Tough As Nails players |
| `heatingGreenhouse` | true | crops a radiator sees are in season for Serene Seasons |
| `tanGeothermalWarmth` | true | geysers, springs and vents warm Tough As Nails players |
| `romanConcreteCureDays` | 1.0 [0-30] | days Roman Concrete Mix takes to set out of water; 0, only in water |
| `pumiceFromTuffChance` | 0.04 [0-1] | pumice from broken tuff |

### [integration]

| setting | default | what it does |
|---|---|---|
| `tfcCompat` | true | build with TerraFirmaCraft's rock and read its seas and rivers |
| `distantHorizonsTerrain` | true | Distant Horizons far terrain from the plate model |
| `distantHorizonsStats` | false | log far terrain timings |
| `unifyOres` | true | one ore per metal in new chunks |
| `oreUnifyOrder` | a list | which mod's ore is kept, first first |
| `unifyOresInExistingChunks` | false | also in chunks made before |
| `geologicalModOres` | **false** | other mods' ores where the geology puts them |
| `removedModBlocksToRock`, `removedModBlockRules` | true, [] | a removed mod's ground blocks become rock; your own rules first |
| `tanStoneHouse` | true | Tough As Nails: a room of volcanic stone pulls one step towards neutral |
| `tanStoneShare` | 0.6 [0.3-1] | share of walls and roof that must be volcanic stone |
| `tanShelterReach` | 8 [4-16] | how far the room is looked for |
| `tanVolcanicWinter`, `tanWinterStepDegrees` | true, 7.0 | the volcanic winter chills Tough As Nails players, one step per this many degrees, two at most |
| `suggestOptionalMods` | true | mention helpful optional mods once |
| `updateNotice` | true | tell operators when a newer version is out |
| `olderWorldNotice` | true | tell operators once that the world was made with an older version |

### [instruments], [sulfur], [diagnostics]

| setting | default | what it does |
|---|---|---|
| `seismographRange` | 4000 | farthest a seismograph looks at a quake |
| `seismographSirenMagnitude` | 6.0 [0-11] | magnitude from which it sounds its siren |
| `turbineMaxFePerTick`, `turbineMinFePerTick` | 480, 80 | a turbine's power at full heat and at the faintest |
| `turbineLargestGeyserFactor` | 3.0 [1-10] | wells' worth from the largest geyser |
| `turbineWellMaxDepth` | 256 [1-512] | deepest well, in casing (96 before 0.12) |
| `wellPumpRate`, `wellPumpEnergyPerBucketBlock` | 100, 40 | a well pump's lift and its cost |
| `coreDrillDepth` | 64 | how deep the core drill bores |
| `sulfurEnabled`, `sulfurDepositChance` | true, 0.25 | sulfur crusts round fumaroles |
| `serverReports` | **false** | a report of how the mod runs, in `<world>/fts_geology/reports/`, kept 14 days |
| `serverReportMinutes` | 10 [1-120] | minutes each line covers |
| `stallReportSeconds` | 30 | after a stall this long, every thread's stack goes to `logs/fts_geology_stall.txt`; 0 off |
| `verboseLog` | false | the mod's running counts in the log |

## Gas settings: fts_geology-gases.toml

| setting | default | what it does |
|---|---|---|
| `[simulation] gases` | true | the whole gas simulation |
| `cellBudgetPerTick` | 8000 | gas cells worked a tick |
| `simulationRadiusChunks` | 8 [2-32] | gas is worked only this near a player |
| `maxCells` | 200000 | above this, gas stops spreading into new cells |
| `caveAirExchangeDays` | 3.0 | days cave gas with nothing feeding it takes to drift back to air; 0 keeps it |
| `[explosions] explosionsBreakBlocks`, `explosionsSpawnFire` | true, true | gas explosions break blocks and start fires |
| `explosionPowerScale`, `maxExplosionPower`, `maxExplosionsPerTick` | 1.1, 10.0, 8 | how strong, the most, how many a tick |
| `[ignition] openFlamesIgnite` | true | torches, fire, lava, campfires and the like set gas off; lanterns never |
| `miningSparkChance`, `burnerFlashbackChance` | 0.005, 0.25 | sparks from mining; burners flashing back |
| `[health] healthEffects`, `smellMessages` | true, true | gases harm; smell hints over the hotbar |
| `[world] volcanoGas` | true | live volcanoes breathe gas (with `volcanicGas` on) |
| `firedampChance`, `karstCo2Chance`, `naturalSeepChance` | 0.15, 0.3, 0.3 | methane in coal caves, CO2 in limestone hollows, burning seeps (new chunks) |
| `coalReleasesMethane`, `outburstChance` | true, 0.03 | mining coal lets methane out; deep outbursts |
| `swampGas` | true | swamps bubble methane |

Technical: `sweepIntervalTicks` 2, `diffusionRate` 0.03, `pressureFlowRate` 0.15, `buoyancyRate` 0.3, `skyVentRate`
0.06, `condensationRate` 0.02.

## Client settings: fts_geology-client.toml

| setting | default | what it does |
|---|---|---|
| `[worlds] reliefByDefault` | true | a new world starts as FT's Geology (Relief); vanilla's default stays with Tectonic or TerraFirmaCraft |
| `[sky] stormClouds` | true | the weather's own clouds instead of vanilla's layer |
| `shaderOvercast` | true | under a shader pack, a full overcast wherever it rains |
| `rainSlant` | 0.35 [0-1] | how far the wind drives rain aslant |
| `[rivers] riverFoam` | true | foam where rivers come down a step |
| `riverFoamSheet` | true | the foam drawn as a sheet on the water |
| `riverDebris` | true | leaves and twigs drifting down rivers |
| `[volcanoes] eruptionClouds` | true | the cloud on an eruption's column, and its lightning |
| `eruptionCloudQuality` | MEDIUM | `LOW`, `MEDIUM`, `HIGH` (about 1.5 times MEDIUM's cost) or `ULTRA` (4 to 5 times) |
| `eruptionCloudBudget` | 4 [0-20] | milliseconds of GPU time a frame the cloud may take; 0 keeps the quality's size |
| `eruptionDetailDistance` | 1.0 [0.25-2] | how far eruption particles are kept in full |
| `smallEruptionClouds` | false | the two nearest small eruptions drawn with the shaded cloud |
| `volcanicWinterHaze` | true | a slight haze in the sky through a volcanic winter |
| `eruptionCloudTimings` | false | the cloud's cost to the log every five seconds |
| `eruptionHintShown` | false | whether the one-line hint on eruption settings has been shown |
| `[geysers] geyserSteamDensity` | 1.0 [0-2] | how much geyser steam; 0 hides it |
| `geyserSteamMaxParticles` | 1500 [0-1500] | steam puffs alive at once |
| `geyserSteamShaderReduction` | true | fewer puffs under a shader pack |
| `geyserSteamShaderMode` | AUTO | `AUTO`, `VANILLA` or `CUSTOM` particle pass |
| `geyserSteamWindDrift` | 1.0 [0-2] | how far the wind bends the upper half of the steam; 0 upright |
| `[sound] soundStreams` | 16 [8-32] | sounds the game may stream at once (vanilla 8); takes effect when the sound engine starts |

## Only the terrain

Want the plates, mountains, rivers and rock layers without the events? Put this in `defaultconfigs/fts_geology.toml`
before making the world; keys you leave out keep their defaults:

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
	travertineTerraceChance = 0.0
[placement]
	petroleumFields = false
```

and in `defaultconfigs/fts_geology-gases.toml`:

```toml
[simulation]
	gases = false
```

That leaves no quakes, no eruptions, no gas, no geysers, no hot springs and no oil fields. Yellowstone and the Plinian
eruptions are off already. The volcanoes stay as sleeping mountains. To leave them out of new land too, add
`largeVolcanoes = false`, `oceanVolcanoes = false` and `volcanoSpawnChance = 0.0` under `[placement]`. The weather
has its own switch, `regionalRain`.

Geothermal ground stays: sinter flats, fumaroles and mud pots are part of the land. They go only with
`hotspotsEnabled = false`, which also takes away the swelling a mantle plume raises.

## Performance

- Quakes, weathering, volcano work and retrogen share one time budget per tick (`tickBudgetMs`, 5 ms).
- New ground is written while it generates, so loading new chunks costs the server tick little.
- In the relief world, `reliefParallelFeatures` decorates chunks side by side on machines with cores to spare.
- Eruption scenes finish land nobody is at within `calderaBackgroundWork` (1.5 ms a tick), nearest to players first.
- Gas cells that do not change go to sleep.
- With Distant Horizons, far terrain is drawn without generating chunks.
- On the client, eruption clouds keep to `eruptionCloudBudget`, and the presets above trade looks for frames.
- If the server stops ticking for 30 seconds, every thread's stack is written to `logs/fts_geology_stall.txt`
  (`stallReportSeconds`). Please attach it to a bug report. With `serverReports` on, `/geology report` hands
  players the server's report to attach as well.

See also: [[Getting Started]], [[FAQ]], [[Changelog 0.12|Changelog-0.12]].
