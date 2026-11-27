## Hot springs

Hot springs form over hot ground: plumes, rifts, volcanic arcs and faults. Each one is fed from a line of mineral water about 50 blocks down, out of an earthquake's reach. A quake can choke a spring's mouth, but not kill it, and a spring buried under its own deposits bores a new vent up through them.

In worlds made with 0.12.0 and later, the pool fills a lined funnel to the brim, with an apron of sinter round it, streaks of sinter and a stream running off down the slope. The water lays rings of colour by its heat.

A spring grows through four stages over game days:

1. **A new pool.**
2. **Microbial mats:** orange and yellow where the water is hottest, brown and green in the cooler shallows.
3. **Sinter and travertine terraces** built up by what the water leaves behind.
4. **Fumarole stage:** the pool dries out, and steam vents and native sulfur are left.

![A hot spring with orange and yellow microbial mats](images/12-hot-spring.jpg)

**Geothermal basins** are flats of sinter with pools, mud pots, sulfur patches and steam vents, found over hot spots, rifts and arcs. With Terralith, its Yellowstone and caldera biomes count as live hot spots.

### New kinds of spring ground (new worlds)

- **Ringed pools** on a basin's floor, at most one giant pool to a basin, and sometimes twin pools.
- **Acid ground** in part of the silica basins: bleached clay, calcite, white terracotta, and native sulfur round the steam vents.
- **Old explosion craters:** round pits 15 to 30 blocks across, full of water, with a rim of thrown rubble. They lie deep in a geothermal basin, on flat dry ground, away from rivers, rift cracks and volcanoes (`explosionCraterChance`, 0.2).
- Trees standing on a spring's deposits die. Basin water is a clearer, darker turquoise.
- Hot springs no longer overlap, whatever order the chunks load in.

### Travertine terraces (new worlds)

White steps of pools round a warm spring on a limestone or marble slope, as at Pamukkale. These springs need no hot ground: a chunk whose first rock is limestone or marble, on a slope of at least one in eight, can get one (`travertineTerraceChance`, 0.0002). The terrace streams run into the pool below.

### What a hot spring is good for

These work in every world.

- **Soaking:** standing in the pool gives brief Regeneration (`hotSpringRegen`) and keeps you from freezing. With Tough As Nails the pool counts as a heat source.
- **The cure** (`hotSpringCure`): soak for 30 seconds and you get five minutes of rest. You get Regeneration for the first two minutes and Health Boost for all five, and poison, nausea and weakness are cleared. The pool's floor adds its own effect: a sinter pool gives Absorption, a travertine pool Haste and a mud pool Resistance, and an acid sulfur pool also clears wither and hunger. Once a game day; dying does not reset it.
- **Cooking** (`hotSpringCooking`): raw food dropped into the pool cooks in half a minute, the whole stack at once. Anything a furnace would cook into food comes out cooked.
- **Greenhouse** (`hotSpringGreenhouse`, with Serene Seasons): crops on watered farmland within 8 blocks of a spring keep growing through winter.
- **Winter:** the pool does not freeze, and ice within 8 blocks of its bed melts. No snow falls on the pool.

Hot springs, geysers and steam vents can also heat radiators; see [[Geothermal Heating and Building|Geothermal-Heating-and-Building]].

### After a quake

When a quake moves the ground under a spring, the spring waits for the slopes round it to settle and is then rebuilt. It waits at most `quakeRepairWaitSeconds` (180 seconds; 30 to 1,200). A pool split by the fault tries to form again on the other side. Rarely, a quake opens a new spring (`quakesOpenNewSprings`).

## Geysers

There are two kinds: large geysers with a core and a chamber underground, and small block geysers.

### Cored geysers

A geyser is a working system, not decoration. A hidden core heats a water chamber deep underground, and the pressure in it drives the geyser through five phases:

1. heating;
2. pressurising, when the water bubbles harder and hisses as it builds;
3. erupting, a jet of water and steam;
4. recharging;
5. cooling down.

Its vent is traced again every second. If you plug it, the pressure forces it open or the jet finds another way out. Side vents become fumaroles, and eruptions build a travertine cone.

![A geyser erupting](images/13-geyser.jpg)

**Three sizes** (new worlds), each with its own cone:

| size | water column | water phase | time between eruptions |
|---|---|---|---|
| small | 8 to 15 blocks | 10 to 30 seconds | 20 to 45 minutes |
| medium | 15 to 25 blocks | 30 to 60 seconds | 40 to 80 minutes |
| large | 30 to 50 blocks | 1 to 2 minutes | 60 to 110 minutes |

`geyserIntervalScale` (1.0) scales the time between eruptions of natural geysers. Old Faithful, in Yellowstone, keeps a cycle of its own.

- **Steam:** the steam swells up from an upright core, and only its upper half leans with the wind (client setting `geyserSteamWindDrift`, 1.0; 0 keeps it upright).
- **Steam scalds** players and mobs that stand in it (`steamDamage`, `steamDamageScale`, `steamHurtsMobs`).
- **A blocked geyser throws its plug:** what stops the vent up to six blocks under open air is thrown out as falling blocks (`ventLaunchesPlugs`). Bedrock, unbreakable blocks, turbines, chests and other blocks with contents, doors and beds are never thrown.
- **Snow:** no snow falls within 8 blocks of a geyser, and it melts the snow and ice already round its vent.
- No geyser is set on a large volcano's upper body, and a geyser whose ground is gone is taken away.

Geysers react to the world around them:
- **Groundwater:** after a wet spell a geyser rests less between eruptions; in a drought it rests longer.
- **Wells:** if nearby wells draw the groundwater down 3 blocks, the geyser only steams.
- **Quakes:** a strong quake shifts its plumbing, so the time between eruptions changes for a while, and hard shaking can set one off.
- **Volcanoes:** while a nearby volcano wakes, geysers go off more often.
- **Turbines and heat exchangers:** either one set on the vent caps it and takes its steam (see [[Power]] and [[Geothermal Heating and Building|Geothermal-Heating-and-Building]]).

### Small block geysers (new worlds)

A **Geyser Nozzle** is a small sinter cone, one to three blocks high, on a flat of sinter. These geysers stand in fields on a basin's floor, over a sealed pipe, and only on silica ground; there are none on slopes. No two are closer than 16 blocks.

A cycle takes eight to twenty minutes: a long quiet with a thin wisp, about a minute of short steam bursts and spattering drops, then the water column (10 to 30 seconds for a small one, 30 to 60 for a middling one), then steam for one and a half times as long. Every player's game works the cycle out from the game time, so these geysers cost the server nothing. A turbine or a well gets no power from them. Anything set over the vent is thrown out when the next eruption comes.

### Yellowstone's hot crust

In Yellowstone's thermal basins, scalding water and boiling mud lie under a thin crust of sinter. It gives way under a running player or a heavy animal; crouch to cross it (`hotCrustBreaks`, `hotCrustChance` 0.03, `hotCrustScald`). `/geology find hotcrust` finds some. See [[Yellowstone]].

## Making your own

- **Geyser Igniter** (prismarine shard and magma block): place it, and after a few seconds of smoking it builds a full geyser system under itself and disappears.
- **Hot Spring** block: put water on it and you have your own spa.

## Player-built geysers (off by default)

With `emergentEnabled = true` in the server config, a pool of water on a layer of rock with lava up to three blocks under it turns into a live geyser. While `emergentDestructive` is also on (its default), its first eruption blows open whatever caps it, which can take a base apart.

The option is **off by default** in new worlds. Natural geysers, the igniter and `/geology place` work either way. While it is off, a player-built geyser lit earlier lies still. A world made with an older version keeps the value in its own `serverconfig/fts_geology.toml`.

## Commands and settings

- `/geology place geyser|hotspring [stage 1-4]` places one where you stand.
- `/geology place giantpool|terraces|crater` builds a giant pool, a travertine stair or an old explosion crater where you stand.
- `/geology find hotcrust [tp]` finds Yellowstone's hot crust.
- `/hydrogeyser spawn [magnitude]` (5 to 20) places a geyser under you, says how high its vent is and warns of another core within 24 blocks. `/hydrogeyser debug` reads the nearest core.
- Settings: `hotSpringSpawnChance`, `hotSpringRadius`, `hotSpringRegen`, `hotSpringCure`, `hotSpringCooking`, `hotSpringGreenhouse`, `travertineTerraceChance`, `explosionCraterChance`, `chamberSpawnChance`, `geyserIntervalScale`, `ventLaunchesPlugs`, `steamDamage`, `steamDamageScale`, `steamHurtsMobs`, `quakeRepairWaitSeconds`, `quakesOpenNewSprings` (rare new springs after quakes), `emergentEnabled`. Client: `geyserSteamWindDrift`.

All commands are for operators.

Advancement: **Old Faithful**.

See also: [[Water and Soil]], [[Power]], [[Geothermal Heating and Building|Geothermal-Heating-and-Building]], [[Volcanoes]], [[Yellowstone]].
