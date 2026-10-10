## Hot springs

Hot springs form over hot ground: plumes, rifts, volcanic arcs and faults. Each one is fed from a line of mineral water about 50 blocks down, out of an earthquake's reach. A quake can choke a spring's mouth, but not kill it, and a spring buried under its own deposits bores a new vent up through them.

A spring grows through four stages over game days:

1. **A new pool.**
2. **Microbial mats:** orange and yellow where the water is hottest, brown and green in the cooler shallows.
3. **Sinter and travertine terraces** built up by what the water leaves behind.
4. **Fumarole stage:** the pool dries out, and steam vents and native sulfur are left.

![A hot spring with orange and yellow microbial mats](images/12-hot-spring.jpg)

Soaking in a spring gives you Regeneration and keeps you from freezing, and the spring melts snow and ice around it. With Tough As Nails its hidden lava counts as a heat source.

**Geothermal basins** are flats of sinter with pools, mud pots, sulfur patches and steam vents, found over hot spots, rifts and arcs. With Terralith, its Yellowstone and caldera biomes count as live hot spots.

## Geysers

A geyser is a working system, not decoration. A hidden core heats a water chamber deep underground, and the geyser goes through five phases:

1. heating;
2. pressurising, when the water bubbles harder and hisses as it builds;
3. erupting, a jet of water and steam;
4. recharging;
5. cooling down.

Its vent is traced again every second. If you plug it, the pressure forces it open or the jet finds another way out. Side vents become fumaroles, and eruptions build a travertine cone.

![A geyser erupting](images/13-geyser.jpg)

Geysers react to the world around them:
- **Groundwater:** after a wet spell a geyser rests less between eruptions; in a drought it rests longer.
- **Wells:** if nearby wells draw the groundwater down 3 blocks, the geyser only steams.
- **Quakes:** a strong quake shifts its plumbing, so the time between eruptions changes for a while, and hard shaking can set one off.
- **Volcanoes:** before a nearby eruption, geysers go off more often.
- **Turbines:** a geothermal turbine set on the vent caps it and takes its steam (see [[Power]]).

## Making your own

- **Geyser Igniter** (prismarine shard and magma block): place it, and after a few seconds of smoking it builds a full geyser system under itself and disappears.
- **Hot Spring** block: put water on it and you have your own spa.

## Player-built geysers (off by default)

With `emergentEnabled = true` in the server config, a pool of water on a layer of rock with lava up to three blocks under it turns into a live geyser. While `emergentDestructive` is also on (its default), its first eruption blows open whatever caps it, which can take a base apart.

The option is **off by default** in new worlds. Natural geysers, the igniter and `/geology place` work either way. While it is off, a player-built geyser lit earlier lies still. A world made with an older version keeps the value in its own `serverconfig/fts_geology.toml`.

## Commands and settings

- `/geology place geyser|hotspring [stage 1-4]` places one where you stand.
- `/hydrogeyser spawn [magnitude]` places a geyser under you; `/hydrogeyser debug` reads the nearest core.
- Settings: `hotSpringSpawnChance`, `hotSpringRegen`, `chamberSpawnChance`, `quakesOpenNewSprings` (rare new springs after quakes), `emergentEnabled`.

Advancement: **Old Faithful**.

See also: [[Water and Soil]], [[Power]], [[Volcanoes]].
