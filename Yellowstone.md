## Where it is

Every new **relief world** (the default world type from 0.12.0) has one Yellowstone, 6,000 to 15,000 blocks from the world's centre and at least 9,000 blocks from the named mountains. It is part of the terrain, so a world made before 0.12.0, or a world of another type, does not have one.

Operators find it with `/geology yellowstone` or `/geology find yellowstone [tp]`.

## The land

- **The caldera:** 2,400 by 1,600 blocks, about a third of the real one, on a swell 400 m high. Its wall is high to the north and east and worn low to the south-west. Inside are two domes and a lake with islands and arms, beaches and a shallow shelf along the shore.
- **Geyser basins:** the Upper, Midway, Lower and Norris basins, with geysers, hot springs, mud pots and steam vents.
- **Old Faithful** stands on its own mound of sinter: a large geyser throwing 30 to 50 blocks of water for one to two minutes, seen from 160 blocks. It keeps a cycle of its own.
- **Grand Prismatic**, with its rings of colour, its fan of microbial mats and orange-brown runoff streaks.
- **Mammoth:** white travertine terraces outside the rim.
- **The canyon:** the river out of the lake drops in two falls, of about 50 and 120 metres, into a narrow canyon with yellow walls of the new block **Altered Rhyolite**. Without Silk Touch it drops one or two clay balls, and now and then a gold nugget, quartz or native sulfur.
- **One climate over the plateau:** needle-leaf forest, bare geothermal ground in the thermal basins, meadow on the broad valley floors. Other mods' biomes leave the plateau alone and stay as they are outside it.
- **Hot crust:** in places, scalding water and boiling mud lie under a thin crust of sinter. It gives way under a running player or a heavy animal; crouch to cross it. Operators find some with `/geology find hotcrust`.
- **Underground:** a magma lens at the bottom of the world with channels up to the basins, and in the caves sinter, sulfur crusts, mud pots and steam vents.

Crops grow fast on the caldera's volcanic soil (`volcanicCropGrowth`).

## Unrest

In this release Yellowstone **does not erupt by itself** (`yellowstoneEruptions = false`). Operators can still play the whole thing with a command (see below).

With `yellowstoneEruptions` turned on, it erupts once in a world, on a day drawn from the world's seed between game days 60 and 200 (`yellowstoneEruptionDaysMin`, `yellowstoneEruptionDaysMax`), counted from when the world first runs with its Yellowstone. A world that has drawn its day keeps it.

Before the eruption comes the unrest, which the screen tells you stage by stage:
- First come two game days of quake swarms under the caldera (`yellowstoneUnrestDays`).
- The geysers play more and more often. The small block geysers' clock runs up to two and a half times faster, more and more geysers play almost without a break near the end, and in the last two minutes every geyser plays without stopping.
- The ground gives way in hollows that sink a block at a time over a few seconds, two to four blocks deep.
- Hydrothermal blasts open craters.
- In the last days, lava fountains 4 to 10 blocks high play at the ring vents.
- In the last stretch a sign comes every half minute, each seen from 160 blocks.

## The supereruption

The scene lasts thirty real minutes:
- Vents open along the ring fracture, a white flash goes up, and a column rises about 4,000 blocks high. An umbrella cloud spreads to about 7,000 blocks in radius, its lobes lit by the sun and shading one another. It is seen from 12,000 blocks.
- **The blast** slows from 150 blocks a second to 60. It fells trees and strips the grass up to 900 blocks out, and tears half the leaves off up to 1,600.
- **Bombs:** at `calderaBombAmount` 2 (0 to 8) about 670 bombs strike the ground, and about 2,400 more are only seen. Each opens a crater with a low rim and a glowing ball of rock in the middle that cools to basalt in time (`calderaBombScars`).
- **The pyroclastic current** runs out up to 5,500 blocks (3,000 the narrow way). It burns and razes what it goes over (`calderaCurrentRazes`: ALL, STRUCTURES or NONE). The foot of stone walls is left standing, broken, as at Pompeii (`calderaRuins`). Villages in its way that no player is near are burnt as it passes, and look ruined in Distant Horizons too (`calderaFarVillages`).
- Living things the current kills, players among them, are left as casts of grey ash in their own shape (`ashCasts`, `ashCastsOfPlayers`). A player's items drop as usual.
- In the outer band of the current and in the blast the trees lie stripped of bark, pointing away from the caldera (`eruptionsFellTrees`).
- **The caldera collapses:** its floor comes down in three shocks, the vents fill with lava and the water boils away. The geysers and hot springs in the boiling ring are silent for good. Only real structures are left standing as columns; mines and cellars go down with their chests.

Places nobody is at are finished in the background (`calderaBackgroundWork`), so you come back to land that is whole. If the server restarts, the scene goes on where it was, and nothing happens twice.

## Afterwards

- **The bomb craters heal:** the burnt ring in 4 game days, the rim and floor in 16, the grass and ferns in 40 (`calderaBombScarHealDays`). The hollow and the ball of rock stay.
- **The ash veil:** a brown-grey sky that never rains, the daylight dimmed and the sun, moon and stars hidden, a few degrees colder. Thick for 4 game days, thin for 25 more (`ashVeilThickDays`, `ashVeilThinDays`).
- **The volcanic winter:** after the veil the world stays colder for three years (`volcanicWinterYears`), with snow, frozen water and slower crops. See [[Weather]].

## Commands and settings

All of these are for operators.

- `/geology yellowstone`: where this world's Yellowstone is.
- `/geology yellowstone status`: its unrest and eruption.
- `/geology yellowstone erupt`: the eruption at once.
- `/geology yellowstone unrest <minutes>`: the unrest from now, with the eruption that many minutes on. It works with `yellowstoneEruptions` off. `/geology yellowstone unrest stop` calls a commanded unrest off before its eruption.
- `/geology yellowstone here`: where you stand in the eruption's current (burnt, razed or out of its way) and how far its work there has got.
- `/geology yellowstone fixpillars`: lets down pillars an older build left standing on the sunken caldera floor.
- `/geology caldera_preview [at <seconds>]` plays the caldera eruption where you stand, optionally from that many seconds in. With `calderaPreviewImpacts` on (the default) it changes the world as the real one does. `/geology caldera_preview stop` stops it and other eruptions started by command, Yellowstone's too.
- `/geology ashveil [clear]`: the ash veil; `clear` ends it.
- `/geology winter`: the volcanic winter (see [[Weather]]).
- Settings: `yellowstoneEruptions` (false), `yellowstoneEruptionDaysMin` (60), `yellowstoneEruptionDaysMax` (200), `yellowstoneUnrestDays` (2), `calderaBombAmount` (2), `calderaBombScars`, `calderaBombScarHealDays` (4), `calderaCurrentRazes` (ALL), `calderaRuins`, `calderaFarVillages`, `calderaBackgroundWork`, `ashCasts`, `ashCastsOfPlayers`, `eruptionsFellTrees`, `ashVeilThickDays` (4), `ashVeilThinDays` (25), `hotCrustBreaks`, `hotCrustChance` (0.03), `hotCrustScald`.

See also: [[Volcanoes]], [[Hot Springs and Geysers]], [[Weather]], [[Plates and Terrain]].
