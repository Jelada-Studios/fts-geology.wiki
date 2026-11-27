A new default world type, Relief, nine hundred and sixty blocks tall at ten metres a block; Yellowstone and its
supereruption; eruptions that follow the kind of volcano; new hot springs and geysers, geothermal heating, farming on
volcanic soil and Roman concrete. This is a beta.
Forge 1.20.1 only; NeoForge 1.21.1 follows about a week after.
0.11.4 never went out on its own: everything listed under it is part of this release.
Changes to the terrain apply to worlds made with 0.12.0 and later; older worlds keep generating as they did, so no
seams appear. Quakes, volcanoes, weather and the instruments work as described here in every world. A config file that
already exists keeps its old values.

**Off by default in this release.** Yellowstone does not erupt of its own accord (`yellowstoneEruptions = false`), and
the large stratovolcanoes have no natural Plinian eruptions (`stratoPlinianChance = 0`); both can be played with a
command. Server reports are off (`serverReports = false`). Every `/geology` and `/hydrogeyser` command is for
operators only (permission level 2), except `/geology report` and `/geology repair`, which every player may use.

Distances are given in blocks; heights of mountains in metres at the relief world's scale.

---

## World and relief

**The Relief world type, now the default.** The world creation screen picks **FT's Geology (Relief)** for a new world
(client setting `reliefByDefault`, on). With Tectonic or TerraFirmaCraft installed vanilla's default stays; with
Terralith installed Relief stays the default and Terralith's biomes come into it through TerraBlender. The type button
says what each of the mod's types is; the others stay in the list: "FT's Geology" (vanilla height, 25 m a block) and
"FT's Geology (Tall)". New worlds.

**A world from Y -64 to Y 896.** Nine hundred and sixty blocks tall, the sea at Y 63, ten metres a block across and
up, a ceiling at about 8,300 m. A collision belt is about 9,000 blocks wide (90 km at the world's scale) and the plates
are wider than the Tall world's. The mountain belts are tiled from pieces cut from real ranges (DEM3, 90 m). In the
relief world vanilla's large ore veins are off: the ores are in the mod's rocks and ore bodies. New worlds.

**A dedicated server makes a relief world too**, when `server.properties` has no `level-type`, or has the
`minecraft:normal` a hosting panel writes, and the world has not been made yet. A world already made, and a type
written out on purpose, are kept.

**Spawn on dry land.** A spawn point that falls in the sea is moved to the nearest dry, level ground. New worlds.

**Rifts.** A continental rift has a stepped floor and faults that wander along it. Down its axis runs either a trough
with lakes or deep cracks with basalt walls that overlap one another; the water in a crack stands at one level.
Geothermal fields lie along the crack about a thousand blocks apart, and the rift floor holds sediment and coal. New
worlds.

**Plains and coasts.** Hollows that had no reason to be there are filled and become alluvial plains, with hills rising
from them. A volcanic arc meets the coast smoothly, with no wall kilometres long; the foothills come down towards the
shore, and a river's mouth goes down to the sea floor without a groove or a step. New worlds.

**Prospecting** (from 0.11.4).
- **Gold pan.** Used on shallow water over sand or gravel. Below a quartz reef there is gold in it, and the pan says how
  far up the stream the reef is and which way it lies. Below a porphyry copper it holds malachite.
- **Density reading.** Crouch and strike the ground with the geologist's hammer: it measures the ore within 40 blocks
  round and 64 down, and names a large ore body within 160 blocks.
- **Field notebook.** Takes down the rocks, the finds and the quakes felt. Three new advancements.
- The hammer, core drill, compass, thermometer, barometer and the generator's gauge read on the same scale. The compass
  reads rifts, arcs and fold belts; the thermometer reads the world's own climate.

**Older worlds.** A 0.11.x world keeps generating its own version's terrain in new chunks, with no seams
(`WorldgenRevision`: 24 in 0.11.3, 91 in this release). The relief world, Yellowstone and the terrain fixes need a new
world; the first time an operator joins an older world they are told so once (`olderWorldNotice`).

## Mountains

**Altitude belts over all the land.** Mountain forest, subalpine forest, the tree line, alpine meadow, alpine scree and
snowfield. Mountains are covered in their own climates up to the top; the old rule of bare stone above Y 330 does not
apply to the relief world. New worlds.

**Folded rock across the whole collision belt**: gneiss, schist, sills of pale granite, marble, quartzite. In a young
belt a long main valley runs down the line where the plates meet, as the Rhône does through the Valais. New worlds.

**Glaciers** on every high range that is wet enough: ice under the snow in the cirques, glacier tongues that come down
below the snow line, a cover of debris on their lower part and moraines at their edges. New worlds.

**Snow and soil on steep ground.** Above the tree line no soil holds on a slope steeper than 45 degrees. Snow does not
lie on a cliff and runs in streaks down steep faces; deep snow follows the climate's own snow line. New worlds.

**Seasonal snow line.** With Serene Seasons the snow line comes down and goes up with the season (`seasonalSnow`, on).
Snow builds up only while it falls, not all at once.

**Mountain forest and subalpine forest** are in the `forest` tag for other mods, and subalpine forest in `taiga` as
well.

**Three named mountains: Everest, K2 and the Matterhorn**, from 30 m data (Copernicus WorldDEM-30). Everest stands at
8,200 m and K2 at 7,950 m, both a little under their real heights to fit under the ceiling; the Matterhorn at its own
4,478 m, its horn sharp. Within 120 blocks of the summit a mountain stands whole, and blends into the land round it
by 600. Its steep faces are its own dark rock, with ice under the snow and bare ice on the valley floors; there are
no trees or hot ground in the snowy parts and no volcano nearby. They are usually 20,000 to 45,000 blocks from spawn
(7,000 to 54,000 over eight seeds); on seed 12345 all three are within 8,100 blocks. `/geology find everest|k2|matterhorn
[tp]` finds them. New worlds.

## Rivers and lakes

**Rivers cut through ridges.** A river that meets a ridge cuts a gorge through it instead of being dammed. A step in a
river can be a waterfall as high as a lake's. New worlds.

**River beds.** A slow river has a wide U, a fast rocky one a V. In a bend the deepest line moves to the outer bank,
with a sand spit on the inner one; it goes at most three blocks under the river's own depth. New worlds.

**Rivers join at a slant.** A tributary comes into the main river at about 45 degrees along the flow. Over three
squares of 8,000 blocks, joins at 90 degrees or more went from one in two to one in three. No ridge is left between the
two waters where they meet. New worlds.

**Wide rivers run in one curve** down their valley: no loops, pockets or 30-block dog-legs. New worlds.

**More streams on mountain slopes.** A stream that meets a rift crack falls into it. New worlds.

**Rivers past large volcanoes.** A river under a large volcano's cone crosses it in a V valley with slopes of about 40
degrees, not a tunnel. Narrow streams cut a gully about eight blocks deep in the cone's slope. New worlds.

**No surface structures in rivers.** Ruined portals, temples, huts and other surface structures are not built in a
river. New worlds.

**Lake shelves.** A lake is one block deep four blocks out, two at eight, three at twelve, then one more block every two
blocks. A lake at sea level keeps the sea's surface. New worlds.

**Lake outlets.** A river leaves a lake at the lake's level, and a large drop becomes a cascade from a notch in the
lake's shelf. Over three squares of 6,000 blocks, 59 of 180 outlets had water running uphill; now none do. New worlds.

**Lakes on slopes and lakes in parts.** A lake on a slope stands behind the sill its river crosses, with no wall of
water at the end of the valley. Lake parts split by a ridge spill over the lowest point of the higher ridge in a
cascade. In karst the water goes down a sinkhole into a cave and out at a spring. New worlds.

**Dry basins stay closed**: shallow lakes, playas and salt crust. The new block **Salt Crust** drops one to three salt
(Spelunkery's or Croptopia's salt if one of them is installed). New worlds.

**Volcano aprons over lake beds.** A volcano's apron thins out over a lake bed, with no stone wall left under the water.
New worlds.

## Volcanoes and eruptions

**Eruptions follow the kind of volcano.** Every world.
- **Hawaiian** (shields and fissures): a lava fountain over the vent all through the eruption, three times the lava, no
  bombs, very little ash. About two minutes.
- **Strombolian** (small stratovolcanoes, rift volcanoes): a burst every 8 to 20 seconds, each throwing 5 to 20
  glowing bombs a few tens of blocks. About a minute and a half.
- **Vulcanian** (stratovolcanoes of size 16 and up, caldera vents): shots like a cannon's, a dark ash column every 21
  to 35 seconds, 4 to 10 bombs a shot thrown hundreds of blocks, pyroclastic currents. About two and a half minutes.

**Pyroclastic currents flow by volume.** A large volcano's current goes far, a small one's a short way; small hollows
fill and spill over. Every world.

**Volcanoes keep their first sleep.** A lava crust cools to basalt. A volcano found in the world sleeps its first
dormancy out in full and does not erupt at once because a player came near. Dormancy lasts 10 to 30 minutes
(`volcanoDormantMinTicks`, `volcanoDormantMaxTicks`). Every world.

**Eruptions go on while watched from afar.** A restless or erupting volcano keeps its own chunks loaded, so the
eruption goes on while it is watched from a few hundred blocks off. Every world.

**What an eruption looks and sounds like.**
- The column rises, turns to cloud and spreads, and leans with the wind. Far ash puffs are nearly opaque. On a server
  with a short view distance a far eruption is drawn as a cloud; a small volcano's cloud is seen from about 1,150
  blocks.
- A bomb's fire and the dust where it lands are seen up to 192 blocks (before: 32). Bombs whistle; where one lands
  stones fly and smoke rises, and those nearby hear the thud and feel it.
- A deep rumble and a slight shake of the screen go with an eruption: a Vulcanian shot is heard from 900 blocks and
  felt from 600, a Strombolian burst from 300 and 200.
- Lightning in the column: a crackle within 160 blocks, a delayed rumble farther off. Strong strikes (about one in five)
  light the sky and the land, up to about 1,500 blocks for a stratovolcano. The game's "hide lightning flashes" option
  turns this off.
- Bombs and their trails hide behind hills, trees, Distant Horizons terrain and the ash cloud.
  Under a shader pack too they are cut pixel by pixel along a far mountain's own edge (before, a trail that had
  gone behind a far volcano could be drawn over it for a second).
- Bomb smoke takes the air's haze with distance: far trails are paler, near ones darker, so near and far are
  told apart.

**Waking signs.** Before an eruption, during the unrest (`volcanoUnrest`, three minutes), there are now ash puffs from
the crater, phreatic steam blasts (a white jet, flying stones, sound and shaking) and thin pale threads of steam from
the fumaroles, besides the swarm of quakes, the swelling ground and the warming springs. A large volcano's flank
fumaroles steam thinly whether it erupts or sleeps. Every world.

**Plinian eruptions of the large stratovolcanoes.** Off in this release (`stratoPlinianChance = 0`). Turned on, that
share of the wakings of a large stratovolcano of size 22 or more whose summit has not been blown off is Plinian (0.03
is about one in thirty; a quarter as many in a rift).
- Ten minutes of unrest (`stratoPlinianUnrestMinutes`): the fumaroles swell, ash, steam blasts, swarms of quakes, a
  warning to players.
- Twelve minutes of eruption: a narrow jet of gas from the crater, a column about 1,400 blocks high, an umbrella cloud
  about 2,400 blocks across drawn out by the wind. The blast fells trees up to 150 blocks off and the current comes
  about 2,000 blocks down the slopes.
- Bombs land 120 to 1,200 blocks off. At `plinianBombAmount` 1 about 650 bombs fall in six minutes, and about 2,300
  more are only seen.
- The summit is blown off for good, 30 to 40 blocks of it. Two minutes later a lava lake two blocks deep fills the
  bottom of the bowl.
- Its effects are saved with the world (`plinianAftermath`) and finished where no one saw them, when those places load
  or in the background. A short volcanic winter follows, a third of Yellowstone's in length and strength.
- A Plinian eruption the volcano started itself can be stopped only from the server console, by no one in game,
  operators included. Only one large eruption runs at a time.
- At least `stratoPlinianGapDays` (3) days apart; the world must be at least `stratoPlinianMinWorldDays` (0) days old,
  by its own clock (`/time set` does not move it on).
- A volcano whose ground has been loaded keeps its clock with nobody near. When it wakes for a Plinian eruption, a
  player must be within `stratoPlinianReach` (4,000) blocks to see it; otherwise it passes unseen and leaves the
  world as it is.

**New volcano shapes.** New worlds.
- **Flank cones**: 0 to 4 cinder cones on the slopes of large stratovolcanoes and shields, about 8 to 18 blocks; a
  short tongue of lava runs from the youngest.
- **Sector collapse**, as at Mount St Helens: 20% of the living large stratovolcanoes and 25% of the dormant ones. A
  horseshoe crater 30 to 45 degrees open, a lobed lava dome inside it with a lava pool in its pit, a hummocky tongue of
  debris in front. A Plinian eruption does not blow their summit off a second time.
- **Stratovolcanoes in rifts**: on a rift's shoulder, broad at the base, with twin summits.
- **Dormant craters**: low mounds instead of a flat disc, debris at the foot of the walls, a broken wall on one side, a
  single bleached, sulfur-crusted fumarole field. When the volcano wakes the plug on its floor is thrown out.
- **Crater lakes**: shallows, rock islets, sometimes a small cone and a beach; ice and snow above the snow line. Dormant
  shields and calderas have a collapsed pit crater.
- A large volcano's crater is finished on servers with a short view distance too (under about ten chunks;
  `largeSummitLoadsGround`), so no flat white disc is left.

**Volcano Igniter.** Lit near the ceiling it builds a lower cone, and it works on wetter and rougher ground. When it
cannot build, it says why: sea level, too much water, a hot spring, a geyser or another volcano's hot ground, rough
ground, or the world's floor too near. Volcanoes built later and summits blown off are sent to Distant Horizons again.

**Eruption settings screen.** Mods, FT's Geology, Config, **Eruptions**, or a key set in Controls ("Eruption
settings", unbound at first). The first eruption you see says where it is in one grey line. Three presets:

| Preset | Small eruptions | Cloud quality | Budget | Particle distance |
|---|---|---|---|---|
| Performance | particles | LOW | 2 ms | 0.5 |
| Balanced (default) | particles | MEDIUM | 4 ms | 1 |
| Quality | shaded cloud | HIGH | 8 ms | 1.5 |

Client settings: `eruptionClouds` (clouds and lightning), `eruptionCloudQuality` (LOW, MEDIUM, HIGH, ULTRA; HIGH costs
about one and a half times MEDIUM, ULTRA four to five times), `eruptionCloudBudget` (4 ms), `smallEruptionClouds` (off),
`eruptionDetailDistance` (0.25 to 2, default 1).

**Houses and trees thrown apart.** A house or a tree that the pyroclastic current or a bomb hits in sight of a player is
thrown apart, its blocks flying outward. Every world.

## Yellowstone

**The land** (relief world, new worlds).
- One in every new relief world, 6,000 to 15,000 blocks from the world's centre and at least 9,000 from the named
  mountains. `/geology yellowstone` or `/geology find yellowstone [tp]` finds it.
- A caldera 2,400 by 1,600 blocks, about a third of the real one, on a swell 400 m high. Its wall is high to the north
  and east and worn low to the south-west. Two domes, a lake with islands and arms, beaches, a shallow shelf along the
  shore.
- The Upper, Midway, Lower and Norris geyser basins. **Old Faithful** on its own mound of sinter: 30 to 50 blocks of
  water for one to two minutes, seen from 160 blocks.
- **Grand Prismatic**, with its rings of colour, its fan of microbial mats and orange-brown runoff streaks. Outside the
  rim, the white terraces of **Mammoth**.
- The river out of the lake falls 50 m and 120 m in two falls into a narrow canyon with yellow walls, of the new block
  **Altered Rhyolite**. Without Silk Touch it drops one or two clay balls, now and then a gold nugget (2%, 6% with
  Fortune III), quartz (4%) or native sulfur (3%).
- One climate over the plateau: needle-leaf forest, bare geothermal ground in the thermal basins, meadow on the broad
  valley floors. Other mods' biomes leave the plateau to the mountain belt and stay as they are outside it.
- **Hot crust**: scalding water and boiling mud under a thin crust of sinter. It gives way under a running player or a
  heavy animal; crouch to cross it. `/geology find hotcrust`. Settings `hotCrustBreaks`, `hotCrustChance` (0.03),
  `hotCrustScald`.
- Underground, a magma lens at the world's floor and channels up to the basins; in the caves, sinter, sulfur crusts,
  mud pots and steam vents.

**Unrest and the supereruption.** Off in this release (`yellowstoneEruptions = false`). Turned on, it erupts once in a
world, between game days 60 and 200 (`yellowstoneEruptionDaysMin`, `yellowstoneEruptionDaysMax`).
- First two days of quake swarms (`yellowstoneUnrestDays`). Then the geysers play more often, the clock of the block
  geysers runs up to two and a half times faster, more and more geysers play almost without a break near the end, and
  in the last two minutes every geyser plays without stopping. The stages are shown on screen.
- The ground gives way in hollows that sink a block at a time over a few seconds, two to four blocks deep;
  hydrothermal blasts open craters; lava fountains 4 to 10 blocks high play at the ring vents in the last days. In the
  last stretch a sign comes every half minute, each seen from 160 blocks.
- The scene lasts thirty minutes: vents open along the ring fracture, a white flash, a column about 4,000 blocks high,
  an umbrella cloud about 7,000 blocks in radius. The cloud's lobes are lit by the sun and shade one another. It is seen
  from 12,000 blocks.
- **The blast** slows from 150 blocks a second to 60. It fells trees and strips the grass up to 900 blocks, and tears
  half the leaves off up to 1,600.
- **Bombs**: at `calderaBombAmount` 2 (0 to 8) about 670 bombs fall and about 2,400 more are only seen. Each opens a
  crater with a low rim and a glowing ball of rock in the middle that turns to basalt in time (`calderaBombScars`). The
  craters heal: the burnt ring in 4 days, the rim and floor in 16, the grass and ferns in 40
  (`calderaBombScarHealDays`).
- **The pyroclastic current** reaches up to 5,500 blocks (3,000 the narrow way). It burns and razes
  (`calderaCurrentRazes`: ALL, STRUCTURES or NONE). The foot of stone walls is left broken, as at Pompeii
  (`calderaRuins`). Far villages are burnt as the current goes over them and look ruined in Distant Horizons too
  (`calderaFarVillages`). Without Distant Horizons the far current reaches the ground.
- Living things the current kills, players among them, are left as casts of ash (`ashCasts`, `ashCastsOfPlayers`).
- In the outer band of the current and in the blast the trees lie stripped of bark, pointing away from the volcano
  (`eruptionsFellTrees`).
- **The caldera collapses**: its floor comes down in three shocks, the vents fill with lava, the water boils away. The
  geysers and hot springs in the boiling ring are silent for good. Only real structures are left standing as columns;
  mines and cellars go down with their chests.
- Places where no one is are finished in the background (`calderaBackgroundWork`). If the server restarts the scene
  goes on where it was; nothing happens twice.
- **The ash veil**: thick for 4 days, thin for 25 (`ashVeilThickDays`, `ashVeilThinDays`). A brown-grey sky, no rain, a
  few degrees colder.

## Geothermal, farming and building

**Hot springs** (new worlds). The pool fills to the brim a lined funnel with a sinter apron; sinter streaks, a stream
down the slope, rings of colour by the water's heat. Ringed pools on the basin floor, at most one giant pool to a basin,
sometimes twin pools. Part of the silica basins have acid ground: bleached clay, calcite, white terracotta, native
sulfur round the steam vents. Trees over a spring's deposits die. The basin water is a clearer, darker turquoise. Hot
springs no longer overlap, whatever order the chunks come in.

**Old explosion craters** (new worlds): water-filled pits 15 to 30 blocks across with debris round them
(`explosionCraterChance`, 0.2).

**Geysers.**
- **Three sizes, each with its own cone** (new worlds): small 8 to 15 blocks of water, medium 15 to 25, large 30 to 50.
  The natural cycle: small ones every 20 to 45 minutes, medium every 40 to 80, large every 60 to 110
  (`geyserIntervalScale`). Old Faithful has a cycle of its own.
- Block geysers stand in fields on the basin floor, over a sealed pipe; there are none on slopes. New worlds.
- The steam swells up from an upright core and only its upper half leans with the wind.
- **Steam scalds** (`steamDamage`, `steamDamageScale`, `steamHurtsMobs`).
- **A blocked geyser throws its plug**, down to six blocks deep (`ventLaunchesPlugs`). Bedrock, unbreakable blocks,
  turbines, chests, doors and beds are not thrown.
- Geysers play more often while a nearby volcano wakes. No geyser is set on a large volcano's upper body, and a geyser
  whose ground is gone is taken away.

**Travertine terraces** (new worlds). White steps of pools round a warm spring on a limestone or marble slope, as at
Pamukkale (`travertineTerraceChance`, 0.0002). The terrace streams run into the pool below.

**What a hot spring is good for.**
- **The cure** (`hotSpringCure`): a player wet for 30 seconds gets five minutes of rest: Regeneration for the first two,
  Health Boost for all five; poison, nausea and weakness are cleared. Sinter adds Absorption, travertine Haste, mud
  Resistance; an acid sulfur pool also clears wither and hunger. Once a day; dying does not reset it.
- **Cooking** (`hotSpringCooking`): raw food thrown into the pool is cooked in 30 seconds.
- **Greenhouse** (`hotSpringGreenhouse`, with Serene Seasons): crops on watered farmland within 8 blocks of a spring
  grow in winter too.
- A hot spring's pool does not freeze in winter, and ice within 8 blocks of its bed melts (in a test 0 of 81 blocks were
  ice, 38 of 81 by a control pool). No snow falls within 8 blocks of a geyser or on the pool, and a geyser melts the
  snow round it.

**Geothermal heating** (new blocks).
- **Heat Exchanger** (7 iron, 1 copper block, 1 heat pipe): takes heat from a hot spring's floor, a geyser's vent, a
  steam vent, a mud pot or a well down to a hot reservoir.
- **Copper Heat Pipe** (8 copper and a water bucket make 8) carries the heat to **Radiators** (4 iron, 4 iron bars, 1
  copper).
- How many radiators a source runs: a hot spring 2 to 4 (`heatingRadiatorsPerSource`, 4), a geyser of Old Faithful's
  size 6 to 12, a steam vent half a source, a mud pot a quarter.
- A pipe runs at most 64 blocks (`heatingMaxPipeLength`) and loses 5% every 16 blocks (`heatingLossPer16Blocks`). With
  heat to spare the radiators run hotter (`heatingAmpleRatio`, 1.5).
- A hot radiator glows, steams lightly and melts snow and ice within 3 blocks (`heatingMeltRadius`), in a volcanic
  winter too. Right-click it to learn where its heat comes from, or why none does. It has its own page in the guide.
  `heatingEnabled` turns all of it off.

**The geothermal turbine.** Its power follows the geyser's size and steam: the smallest geyser gives one well's worth,
one of Old Faithful's size three (`turbineLargestGeyserFactor`). A fifth at boiling, all of it when the chamber is at
its hottest; at most about 1,440 FE/t (3 times `turbineMaxFePerTick`, 480). A well down to a hot spring's chamber gives
power by the spring's stage of growth. `turbineWellMaxDepth` goes from 96 to 256, for Yellowstone's chambers about 235
blocks down.

**Create.** A Crankshaft set on a turbine while crouching turns a Create shaft (a Create shaft, an andesite casing and
3 iron; only with Create 6 or later installed). 480 FE/t is 16,384 stress units at 64 rpm.

**Gas mask.** The activated carbon filter holds back only H2S and SO2: it does **not** protect from CO.

**Volcanic soil.** Crops grow **three times** as fast (`volcanicCropGrowth`, at most 4) on and round a large volcano,
in the volcanic highland and geothermal basin biomes, in Yellowstone's caldera, on the aprons of small and medium
volcanoes, and on eruption ash two days old. Fresh ash smothers a field (half speed); a geyser basin's hot ground adds
25%. Struck on soil, the hammer says how fast crops grow there.
- **Ash as fertiliser** (`ashFertiliserChance`, 0.5): volcanic ash works like bone meal, half the time. Used while
  crouching it spreads the ash on the ground.
- Other mods' plants: the `fts_geology:volcanic_fertile` tag (`#minecraft:crops`, Farmer's Delight rice, Farmer's
  Respite tea and coffee, Vinery grapes, Farm & Charm tomatoes). Plants that grow on their own tick get extra random
  ticks round players (`volcanicSoilExtraTicks`).

**Heated rooms and Serene Seasons.** A crop a hot radiator can see (`heatingGreenhouse`) is in season for Serene
Seasons: it grows at summer speed, takes bone meal and does not break. It needs light and watered farmland, within 6
blocks of the radiator and at most 3 blocks above it or 1 to 2 below; a radiator can also go under the field, as floor
heating. In a test (4 minutes of winter, open air) a field with a radiator grew 4.7 stages on average, one under glass
3.7, an open field 0.8.

**Tough As Nails.** None of this needs Tough As Nails; its thermometer shows each warmth.
- **A house of volcanic stone** (`tanStoneHouse`): a room whose walls and roof are mostly volcanic stone (`tanStoneShare`,
  0.6) pulls its temperature one step towards neutral. The stones: tuff, basalt, rhyolite and their cut forms, pumice
  block, tuff bricks, polished tuff, Roman concrete (tag `fts_geology:insulating_stone`).
- **Radiators** (`heatingToughAsNails`): a hot radiator within 6 blocks in a closed room (`heatingWarmthReach`) warms by
  one step, two with heat to spare, never past warm.
- **Geothermal warmth** (`tanGeothermalWarmth`): one step within 12 blocks of a geyser, 8 of a hot spring, 4 of a steam
  vent, mud pot or block geyser.
- **Volcanic winter** (`tanVolcanicWinter`): one step colder for every 7 degrees (`tanWinterStepDegrees`), at most two.

**Roman and Pompeian materials** (new).
- **Pozzolana**: 1 volcanic ash makes 1. In a Create millstone 1 tuff gives 2 pozzolana and a 10% chance of pumice.
- **Quicklime**: travertine, marble, calcite or dripstone in a furnace or a blast furnace.
- **Roman Concrete Mix**: 1 quicklime, 3 pozzolana and 4 gravel, tuff or pumice make 8. It sets at once in water,
  in about a game day in the open (`romanConcreteCureDays`).
- **Roman concrete**: blast resistance 15; in a quake it takes damage one Mercalli degree later than ordinary concrete;
  it bears 400 blocks over it and spans up to 8 blocks over a gap as arches and domes. Tag `fts_geology:quake_resistant`.
- **Polished tuff**, **tuff bricks** (in the stonecutter too) and the **pumice block** (4 pumice make 1). With the
  Trials mod installed its tuff blocks are used.
- Light stone: tuff weighs about 0.6 of ordinary stone and pumice about 0.35, so a roof of them bears more ash.
- Pumice drops from broken or blasted tuff at 4% (`pumiceFromTuffChance`, 2% more for each Fortune level, none with
  Silk Touch), and at 6% from ash four layers deep or more.

## Earthquakes

**Earthquakes at the world's own scale** (from 0.11.4). A quake's distances follow the world type, and its shaking the
equation of Allen et al. (2012): near a magnitude 7 it is Mercalli VIII to IX. Shaking under Mercalli III reaches only a
player who is standing still or asleep (`faintQuakesOnlyAtRest`). The warning comes when a station records the P wave:
none at the fault, about six seconds 3,000 blocks off. Every world.

**Half as many quakes.** `quakeRecurrenceDays` goes from 8 to 16 and `smallQuakeRate` from 1 to 0.5. A player living on
a plate boundary feels about one quake an hour of play, a third of them faint; a damaging one (Mercalli VI) comes about
once in two game months. Every world.

**Faster repair.** Slopes settle in pieces of 64 by 64 blocks, the nearest to a player first. Hot springs and rivers
wait at most `quakeRepairWaitSeconds` (180 seconds, 30 to 1,200). In an M7.5 rift test the hot springs were renewed in
4.5 minutes instead of 11.5; a river cut by the fault, never repaired before, came back in about five. Every world.

**A repaired river follows the moved ground.** Its water comes down along the flow and never rises; steps of three
blocks or more went from 33 to 4. A quake fills the river bank it lowered with water, and landslide debris stops at the
river's bank. Every world.

**What a quake leaves whole.** A hot spring's pool split by the fault tries to form on the other side. Chunks the ground
moved are written to Distant Horizons again. Chests and two-part blocks are kept: a container that cannot be placed
drops what it holds, and a split bed, door or double chest is mended or dropped. Moving ground is not left half way by
a restart or by `/geology quake cancel`. Villages fall the way buildings do. Deep natural quakes shake the surface
without opening a fault in it. Quakes happen only in the Overworld. Every world.

**Seismic Isolator** (new block). 6 iron, 2 copper and a slime ball make 2.
- Each bears the 5 by 5 area round it up to 48 blocks above its own height, and areas that touch count as one building.
- Over the area it bears, shaking breaks nothing, the ground does not liquefy and no landslide starts. A fault passing
  under it lifts or drops the building in one piece with its chests (at most 96 blocks high and 1,024 columns).
- In an M8.5 rift test a tower on isolators slid two blocks in one piece with its seven diamonds still in the chest;
  the tower without them fell.
- A new advancement, **Safety First**, under "On the Paper".

**Seismograph and terminal.** The station list sets the seismographs that read the last quake in order of the P wave's
arrival: the first in gold, the others "+x.x s". A button switches between nearest and first to read (a player's
suggestion on GitHub). Under the map: the last quake the network read, its size, how long ago, how many stations. The
thermometer, barometer and hygrometer can hang on a wall. Terminal devices read 12 blocks up and down.

## Weather and winter

**Rain that follows the place** (from 0.11.4). Rain follows the place's yearly rainfall and how hard it is raining. A
storm rains more on the slopes facing the wind and less in their rain shadow; a big river rises with the storms over
its catchment. Every world.

**Salt fields** (from 0.11.4). Farmland watered from the sea takes salt and its crops grow less and less, until rain or
fresh water washes it out (`seaWaterSalty`). Every world.

**Mud dries now.** Every world.

**Floods and ponds off by default.** `riverFloods` and `rainPondsInHollows` are now off by default (they were on). The
new `seasonalHighWater` (off) spreads a river's seasonal high water over its banks with Serene Seasons;
`seasonalRivers` stays on.

**Puddles only where water cannot run off.** If there is lower ground within two blocks, no puddle forms. In a test box
769 puddles went down to 55, and all 716 on slopes are gone. Every world.

**Volcanic winter.** Three years after Yellowstone (`volcanicWinterYears`). The cold sets in over 5 days, is hardest in
the first third, then dies away. A year is Serene Seasons' year, or 96 days without it (`volcanicWinterDaysPerYear`).
- At its hardest it is 18 degrees colder at the caldera (`volcanicWinterCooling`, 0 to 25) and 2.5 degrees far off.
  Rain turns to snow within about 2,000 blocks on plains and about 5,000 in forest, and everywhere in taiga and the
  mountains.
- Crops slow down: at 7 degrees colder they grow at 37%, at 2.5 degrees at 78%, never under 30%
  (`volcanicWinterCropSlowdown`). Crops under glass or by a hot spring or a radiator are not touched.
- With Serene Seasons snow builds up and water freezes, and the thaw follows its settings. Without Serene Seasons the
  mod builds up and clears the snow itself (`volcanicWinterSnowSettles`); it leaves the place's own snow and snow a
  player put down alone.
- A light haze in the sky on the client (`volcanicWinterHaze`).

## Performance

**No more running out of memory in pregeneration.** The gas system kept every new chunk in a queue. In a measurement
over 142,000 chunks the chunks held in memory went from 42,000 (5.8 GB) to 4,000 to 7,000 (1.1 to 1.7 GB).

**No more stalls in pregeneration.** Puddles at a chunk's edge do not load the next chunk on the server thread, and a
hot spring's growth does not touch unloaded chunks.

**No stall when entering new land.** The surface pass (hot springs, travertine and the like) waits until the river
squares it needs are worked out in the background, instead of waiting for them on the server thread (a stall of up to
8 seconds was measured).

**Eruption land finishes near players first.** After a supereruption or a Plinian eruption, the background work that
lays the ash and burns the land starts at the chunks nearest to a player and does several chunks a tick within its
budget, so the land around you no longer stays half green, half grey for long.

**Parallel decoration in the relief world.** `reliefParallelFeatures` decorates chunks that do not touch one another
at the same time: AUTO turns it on at 12 threads and more, and off with C2ME.

**Measured.** On a bare server Chunky made about 250 to 320 chunks a second (on a laptop; the figure moves with the
power mode). In a large pack rehearsal (Serene Seasons, C2ME, Distant Horizons, Flowing Fluids, Dynamic Trees) the mod
took 4 to 7% of the server's time, 7 to 11% while flying fast to explore.

**Eruption clouds keep to a time budget** (`eruptionCloudBudget`) and are drawn smaller when they go over it.

**Cheaper rain and river foam.** By rivers the rain and foam are drawn at about half the cost.

## Compatibility

**Terralith and TerraBlender mods** (Biomes O' Plenty and others): their biomes come into the relief world, except on
Yellowstone's plateau. A data pack that brings its own Overworld keeps the relief generator.

**Distant Horizons.** Far terrain comes from the mod's map (`distantHorizonsTerrain`). Large cones, aprons and the
named mountains' dark faces show, and far terrain is lit. Volcanoes built later, summits blown off, chunks a quake moved
and burnt villages are written again. On a server a single `/dh pregen` is advised for the first far terrain.

**Shader packs.** Tried with iterationT and Complementary (Oculus). Fixed: the grey screen during an eruption, the
cloud missing in large packs, bomb smoke seen through leaves and far mountains. Ash, current and column sit right on
Distant Horizons terrain. Under shaders the eruption's shock rings are white and fade as they spread, and the smoke
puffs are drawn smoothly instead of as grey squares. Known limits: under shaders lightning lights only the game's own
terrain, and Complementary paints far puffs its own fog colour. For bug reports, the client command
`/ftsdebug ash <mask>` turns the eruption's sky layers off one by one.

**C2ME.** `reliefParallelFeatures` at AUTO turns off when C2ME is installed.

**Chunky.** Surface work skipped in pregeneration (hot springs and the like) is finished once Chunky is done, or after
30 quiet seconds (`surfaceCatchupAuto`).

**Flowing Fluids.** No film of water an eighth of a block thick is left in a hot spring after a quake, nor at block
geysers, craters, cleared plants and leaves in the current. Known limit: water at the old place of a pool that moved,
and in rift pits, stays.

**Serene Seasons, Tough As Nails, Create, GregTech**: optional bindings, none of them a dependency. GregTech's veins take
the mod's rocks for stone, and GregTech's ores are left out of `unifyOres`.

**Network version 10 goes to 26**: the server and every player must use the same jar. MixinExtras 0.4.1 is inside the
jar. Client packets do not run client code on a LAN guest's server.

**Addon API 2 goes to 7**: plates, quakes and wave arrivals, starting a quake with a focal depth, climate, storms,
pressure, player structure marks, boxes quakes leave alone (`protectFromQuakes`).
Version 7: a mod whose roofs are not blocks of the world (a ship drawn as an entity) can tell the rain where they are:
`FtsGeologyApi.Client.registerShelter` (the slanted rain and the snow stop on the roof and do not blow in under it),
`invalidatePrecipitation` for a roof that moves, and `registerRainRoof` for the server (dry under it).

**Release jars** are built from the tag on GitHub Actions, with a SHA-256 list and a build attestation
(`gh attestation verify`).

## Commands and settings

**Operators only, with two exceptions.** Every `/geology` and `/hydrogeyser` command needs permission level 2, except
`/geology report` (once a minute for players who are not operators) and `/geology repair` (once in 10 seconds), which
every player may use. Replies are echoed to the
other operators as vanilla's commands are. The operator check does not depend on the order mods load in.

**Changed server defaults** (`fts_geology.toml`; a config file that exists keeps its values):
- `quakeRecurrenceDays` 8 to 16, `smallQuakeRate` 1 to 0.5
- `turbineWellMaxDepth` 96 to 256
- `riverFloods` true to false, `rainPondsInHollows` true to false
- `ashWeathering` 1.0 to 0.2

**Commands.**
- Finding: `/geology find <place> [tp]` (new places: `everest`, `k2`, `matterhorn`, `yellowstone`, `hotcrust`),
  `/geology yellowstone`
- Yellowstone: `/geology yellowstone status`, `erupt`, `unrest <minutes>` (works with the setting off), `unrest stop`,
  `here`, `fixpillars`
- Plinian: `/geology plinian [seconds]`, `/geology plinian here [seconds]` (the land is not touched),
  `/geology plinian aftermath`
- Scene: `/geology caldera_preview [at <seconds>]`, `/geology caldera_preview stop` (stops eruptions started by command
  and Yellowstone), `/geology ashveil [clear]`
- Bombs for filming: `/geology bombs mark [size [seconds]]`, `/geology bombs place <x z> [size [seconds]]`, `list`,
  `remove <n>`, `clear`
- Volcanic winter: `/geology winter`, `/geology winter start [years]`, `skip <days>`, `stop`
- Readings: `/geology tan [player]`, `/geology heating`, `/geology fertile`, `/geology station read <pos>`
- Surface work: `/geology surface catchup [status|stop]`
- Also new: `/geology magma [x z]`, `/geology place giantpool|terraces|crater`, `/geology quake shelter <from> <to>`,
  `/geology bombscars [age <days>]`, `/geology fertile run <passes>`
- Report: `/geology report` (saves to `fts_geology_reports/` in the player's game folder; says it is off when reports
  are off). Every player may use it.
- Repair: `/geology repair` looks at the nearest large volcano and, if its summit was never finished, puts it right.
  Every player may use it. The same check runs by itself when a player stands on such a volcano.
- `/hydrogeyser spawn` says the height of the geyser's vent and warns of another core within 24 blocks.

**Server reports** (`serverReports`, off in this release). When on, one JSON line for every ten minutes in
`<world>/fts_geology/reports/report-YYYY-MM-DD.jsonl`, kept for 14 days: tick time, the mod's share by part, warnings,
players online, events (quakes, eruptions, Plinian eruptions and attempts to stop them). While an eruption is in sight,
players' games tell the server their frame rate, the cloud's GPU time, the shader pack and whether Distant Horizons is
there. No data leaves the server or the players' games.

## Fixed

- **Seismographs no longer miss quakes after a restart** (GitHub #4).
- **A crash in world generation without TFC** ("Cannot invoke Holder.is ... because b is null" in `TfcCompat.river`):
  when another mod's biome source leaves a spot with no biome, it takes the nearest biome around it, and the log names
  that source once.
- **Pregeneration memory and stalls**: see Performance.
- **Vanilla 1.20.1's "Failed to store chunk ... ConcurrentModificationException"**, when a chunk waiting to be saved was
  read back, and the half chunk it left, are gone.
- **A world's terrain stamp that could not be read** (a sync program, a backup) is tried again, never written over, and
  a copy is kept. Every world.
- **Straight canals across plains, streams stopping in a dimple, a dry line of grass between a lake and its river**:
  gone. New worlds.
- **A groove where a river's water meets the sea** and rain and foam by rivers drawn too dear. Every world.
- **Puddles at chunk edges** no longer hold up pregeneration.
- **Shader packs**: the grey screen during an eruption, the cloud not showing in large packs, bomb smoke through leaves
  and far mountains.
- **Flowing Fluids**: thin water films left after quakes and other changes, as listed under Compatibility.

---

## Settings and commands added

Server (`fts_geology.toml`):
- `yellowstoneEruptions`: Yellowstone erupts of its own accord (off).
- `yellowstoneEruptionDaysMin`, `yellowstoneEruptionDaysMax`: the game days between which it erupts (60, 200).
- `yellowstoneUnrestDays`: days of unrest before it (2).
- `stratoPlinianChance`: share of large stratovolcano wakings that are Plinian (0).
- `stratoPlinianGapDays`: least days between Plinian eruptions (3).
- `stratoPlinianMinWorldDays`: least age of the world for one (0).
- `stratoPlinianReach`: how near a player must be for a volcano nobody is at to wake for one (4000).
- `stratoPlinianUnrestMinutes`: minutes of unrest before one (10).
- `plinianBombAmount`: how many bombs a Plinian eruption throws (1).
- `plinianAftermath`: a Plinian eruption's effects are saved and finished later.
- `calderaPreviewImpacts`: the caldera eruption changes the world where it is loaded.
- `calderaShockBreaksBuilds`: its pressure wave strips glass, doors, fences and torches off builds (off).
- `calderaBombAmount`: how many bombs Yellowstone throws (2, 0 to 8).
- `calderaBombScars`: bombs leave craters.
- `calderaBombScarHealDays`: days the craters' burnt rings take to heal (4).
- `calderaCurrentRazes`: what the current destroys (ALL, STRUCTURES, NONE).
- `calderaRuins`: stone walls are left broken at their foot.
- `calderaFarVillages`: far villages are burnt as the current passes.
- `calderaBackgroundWork`: milliseconds a tick for finishing places no one is at in the background (1.5; 0 leaves
  them until a player goes there).
- `ashCasts`, `ashCastsOfPlayers`: things and players killed by the current are left as ash casts.
- `eruptionsFellTrees`: blast and current fell trees.
- `ashVeilThickDays`, `ashVeilThinDays`: length of the thick and thin ash veil (4, 25).
- `volcanicWinterYears`: length of the volcanic winter (3).
- `volcanicWinterCooling`: degrees colder at the caldera at its hardest (18, 0 to 25).
- `volcanicWinterDaysPerYear`: a year's length without Serene Seasons (96).
- `volcanicWinterCropSlowdown`: how much the winter slows crops (0.09).
- `volcanicWinterSnowSettles`: the mod lays and clears winter snow without Serene Seasons.
- `largeSummitLoadsGround`: a large volcano's crater is finished on servers with a short view distance.
- `hotCrustBreaks`, `hotCrustChance`, `hotCrustScald`: Yellowstone's hot crust gives way, how much of it, and whether it
  scalds.
- `heatingEnabled`: geothermal heating on or off.
- `heatingRadiatorsPerSource`: radiators a hot spring runs (4).
- `heatingMaxPipeLength`: longest heat pipe (64).
- `heatingLossPer16Blocks`: heat lost every 16 blocks of pipe (5%).
- `heatingAmpleRatio`: heat to spare at which radiators run hotter (1.5).
- `heatingMeltRadius`, `heatingMeltSamples`: how far a radiator melts snow and ice, and how many spots it tries.
- `heatingWarmthReach`: how far a radiator warms a player under Tough As Nails (6).
- `heatingToughAsNails`: radiators warm Tough As Nails players.
- `heatingGreenhouse`: crops a radiator sees are in season for Serene Seasons.
- `tanStoneHouse`, `tanStoneShare`, `tanShelterReach`: the volcanic stone house, its share of stone (0.6) and how far
  its room is looked for.
- `tanGeothermalWarmth`: geysers, springs and vents warm Tough As Nails players.
- `tanVolcanicWinter`, `tanWinterStepDegrees`: the volcanic winter chills them, one step per so many degrees (7).
- `volcanicCropGrowth`: crop growth on volcanic soil (3, at most 4).
- `volcanicSoilExtraTicks`: extra random ticks for plants that grow on their own tick.
- `ashFertiliserChance`: volcanic ash works as bone meal (0.5).
- `hotSpringCure`, `hotSpringCooking`, `hotSpringGreenhouse`: the cure, cooking and the winter greenhouse.
- `travertineTerraceChance`: travertine terraces (0.0002).
- `explosionCraterChance`: old explosion craters (0.2).
- `geyserIntervalScale`: scales the geysers' natural cycle.
- `ventLaunchesPlugs`: a blocked geyser throws its plug.
- `steamDamage`, `steamDamageScale`, `steamHurtsMobs`: steam scalds, how much, and mobs too.
- `quakeRepairWaitSeconds`: longest wait before springs and rivers are repaired (180, 30 to 1,200).
- `faintQuakesOnlyAtRest`: faint shaking reaches only players at rest.
- `turbineLargestGeyserFactor`: wells' worth of power from the largest geyser (3).
- `romanConcreteCureDays`: days Roman concrete takes to set in the open (1).
- `pumiceFromTuffChance`: pumice from broken tuff (0.04).
- `reliefParallelFeatures`: parallel decoration in the relief world (AUTO).
- `distantHorizonsStats`: far terrain timings in the log (off).
- `seasonalSnow`: the snow line moves with Serene Seasons.
- `seasonalHighWater`: seasonal high water spreads over the banks (off).
- `surfaceCatchupAuto`: surface work skipped in pregeneration is finished afterwards.
- `serverReports`, `serverReportMinutes`: server reports (off) and their interval (10).

Client (`fts_geology-client.toml`):
- `reliefByDefault`: Relief is the default world type.
- `eruptionClouds`: eruption clouds and lightning.
- `eruptionCloudQuality`: LOW, MEDIUM, HIGH or ULTRA.
- `eruptionCloudBudget`: frame time the clouds may take (4 ms).
- `eruptionDetailDistance`: how far eruption detail is drawn (0.25 to 2).
- `smallEruptionClouds`: small eruptions drawn as shaded clouds (off).
- `volcanicWinterHaze`: haze in the sky during a volcanic winter.
- `geyserSteamWindDrift`: geyser steam leans with the wind.
- `geyserSteamDensity`, `geyserSteamMaxParticles`: how much geyser steam (1.0) and the most puffs at once (1500).
- `geyserSteamShaderReduction`, `geyserSteamShaderMode`: fewer puffs under a shader pack, and which particle pass
  (AUTO, VANILLA or CUSTOM).
- `eruptionCloudTimings`: the eruption cloud's cost written to the log (off).
- `eruptionHintShown`: whether the hint on the eruption settings has been shown.

Commands (every player):
- `/geology report`: save a server report to the player's game folder (when `serverReports` is on).
- `/geology repair`: finish the nearest large volcano if its summit was left unfinished.

Commands (operators):
- `/geology find everest|k2|matterhorn|yellowstone|hotcrust [tp]`, `/geology yellowstone`: find the new places.
- `/geology yellowstone status|erupt|unrest <minutes>|unrest stop|here|fixpillars`: Yellowstone's state and scene.
- `/geology plinian [seconds]`, `/geology plinian here [seconds]`, `/geology plinian aftermath`: a Plinian eruption.
- `/geology caldera_preview [at <seconds>]|stop`: the caldera scene, and stopping eruptions started by command.
- `/geology ashveil [clear]`: the ash veil.
- `/geology bombs mark|place|list|remove|clear`: bombs placed for filming.
- `/geology winter [start [years]|skip <days>|stop]`: the volcanic winter.
- `/geology tan [player]`, `/geology heating`, `/geology fertile`, `/geology station read <pos>`: readings.
- `/geology surface catchup [status|stop]`: finish surface work skipped in pregeneration.
- `/geology magma [x z]`: the magma body under a column.
- `/geology place giantpool|terraces|crater`: a giant pool, travertine terraces or an old explosion crater here.
- `/geology quake shelter <from> <to>`: a box the quakes leave alone, as an addon sets one.
- `/geology bombscars [age <days>]`: the bomb craters kept and how far they have healed; `age` makes them older.
- `/geology fertile run <passes>`: the extra soil ticks run round you, for a test.
- `/ftsdebug ash <mask>` (client): turn the eruption's sky layers off one by one, for bug reports.

See also: [[Commands and Config]], [[Yellowstone]], [[Geothermal Heating and Building|Geothermal-Heating-and-Building]].
