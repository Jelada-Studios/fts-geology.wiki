## Where volcanoes are

The plate setting decides the volcano:

| type | where | shape |
|---|---|---|
| **Stratovolcano** | subduction arcs, rift shoulders | steep layered cone with a narrow crater |
| **Shield** | hot spots, ocean floor | broad, gentle dome holding a wide lava lake |
| **Fissure** | rifts | no cone: a line of spatter ramparts and long lava ponds |
| **Caldera** | hot spots | a huge collapsed hollow ringed by a fault scarp, with a dome rising in the middle |

Each type comes in three sizes. Small ones form in suitable ground as chunks load. Medium ones come from commands or retrogen. Large ones are part of the mod's own terrain: stratovolcanoes about 150 blocks tall, shields and calderas about 400 blocks across. Each volcano is **active**, **dormant** or **extinct**.

At sea you also find shield and strato islands, flooded calderas with a young cone inside, and, along a plume's trail, worn islands, atolls and flat-topped guyots.

The greatest volcano of all, Yellowstone, has its own page: [[Yellowstone]].

## Volcano shapes (new worlds)

Worlds made with 0.12.0 or later get these:
- **Flank cones:** up to four cinder cones on the slopes of large stratovolcanoes and shields. A short tongue of lava runs from the youngest.
- **Sector collapse**, as at Mount St Helens: on part of the large stratovolcanoes, living and dormant, one side of the summit is gone. A horseshoe crater opens to one side, with a lobed lava dome inside it and a lava pool in its pit, and a hummocky tongue of debris lies in front.
- **Stratovolcanoes in rifts:** on a rift's shoulder, broad at the base, with twin summits.
- **Dormant craters:** low mounds instead of a flat floor, debris at the foot of the walls, a wall broken on one side and a single bleached, sulfur-crusted fumarole field. When the volcano wakes, the plug on its floor is thrown out.
- **Crater lakes:** shallows, rock islets, sometimes a small cone and a beach; ice and snow above the snow line. Dormant shields and calderas have a collapsed pit crater.

A large volcano's crater is finished even on a server with a short view distance (`largeSummitLoadsGround`), so no flat white disc is left where the summit should be.

## Eruptions

A volcano sleeps, wakes, then erupts. A volcano found in the world sleeps out its first quiet spell in full, so it does not erupt just because a player came near. Quiet spells last 10 to 30 minutes (`volcanoDormantMinTicks`, `volcanoDormantMaxTicks`).

How it erupts depends on the kind of volcano:

| style | volcanoes | what you see | length |
|---|---|---|---|
| **Hawaiian** | shields, fissures | a lava fountain over the vent all through the eruption, three times the lava, no bombs, very little ash | about 2 minutes |
| **Strombolian** | small stratovolcanoes, rift stratovolcanoes | a burst every 8 to 20 seconds, each throwing 5 to 20 glowing bombs a few tens of blocks | about 1.5 minutes |
| **Vulcanian** | larger stratovolcanoes, caldera vents | cannon-like shots, a dark ash column every 21 to 35 seconds, 4 to 10 bombs a shot thrown hundreds of blocks, pyroclastic flows | about 2.5 minutes |

The lengths are at the default `volcanoEruptTicks` (one minute), which each style stretches by its own share.

![A medium stratovolcano erupting at night](images/07-strato-eruption.jpg)

**What it looks and sounds like:**
- The column rises, turns to cloud, spreads and leans with the wind. On a server with a short view distance a far eruption is drawn as a cloud; a small volcano's cloud is seen from about 1,150 blocks.
- Bombs whistle as they fly. Their fire and the dust where they land are seen up to 192 blocks off. Where one lands, stones fly and smoke rises, and those nearby hear the thud and feel it.
- A deep rumble and a slight shake of the screen go with an eruption: a Vulcanian shot is heard from 900 blocks and felt from 600, a Strombolian burst heard from 300 and felt from 200.
- Lightning flickers in the column: a crackle within 160 blocks, a delayed rumble further off. About one strike in five lights the sky and the land, up to about 1,500 blocks away for a stratovolcano. The game's "hide lightning flashes" option turns this off.
- Bombs and their trails hide behind hills, trees, Distant Horizons terrain and the ash cloud.

A restless or erupting volcano keeps its own chunks loaded, so the eruption goes on while you watch it from a few hundred blocks off.

**It warns you first.** In the three minutes of unrest before an eruption (`volcanoUnrest`):
- a swarm of small quakes starts under it, and seismographs log the swarm and sound their siren when it gets dense;
- the ground swells, and the geothermal probe reads it;
- hot springs around it steam harder, geysers go off more often and fumaroles thicken;
- ash puffs from the crater, phreatic steam blasts throw out a white jet and stones with a bang and a shake, and thin pale threads of steam rise from the fumaroles.

A large volcano's flank fumaroles steam thinly whether it erupts or sleeps.

**The hazards:**
- **Lava** flows and starts fires. A lava crust cools to basalt. At the default one-minute eruption the flows run 100 to 140 blocks down a large volcano; for longer ones raise `volcanoEruptTicks` and `volcanoLavaCoolSeconds` together (three minutes and 30 seconds reach about 200 blocks). Minecraft lava runs only a few blocks over flat ground, so flows end near the volcano's foot.
- **Bombs** fall round the crater and down the flanks: a Strombolian burst's a few tens of blocks off, a Vulcanian shot's hundreds (`volcanoBombReach`). A bomb falling into lava sinks, so the crater lake does not fill up with rock.
- **Pyroclastic flows** pour out of stratovolcanoes and calderas: clouds of hot ash and gas, faster than you can run. A flow carries a volume of ash: a large volcano's runs past the foot of its flank, a small one's dies on the slope, and small hollows fill and spill over. They burn, strip leaves, break glass and set wooden buildings on fire.
- **Felled trees:** the blast and the flows knock trees down, bark stripped, pointing away from the volcano (`eruptionsFellTrees`). A house or a tree that a flow or a bomb hits in sight of a player is thrown apart, its blocks flying outward.
- **Ash** falls in layers downwind. Three layers bury crops and turn farmland back to dirt. A flat roof gives way under it: glass and wool after two layers, wood after a few, stone at almost a full block, sooner in the rain. Obsidian and metal hold, sloped roofs shed it, and a light roof of tuff or pumice carries a layer or two more. Ash in the air turns the view grey. Under open sky it wears away about a layer every five game days, twice as fast in the rain (`ashWeathering`).
- **Volcanic gas** (carbon dioxide) lies in the crater and in hollows on the slopes. Inside it you get short of breath, slow and dizzy, and after 30 seconds it hurts. It puts out torches and kills plants, so bare ground gives it away.

Ground an eruption burns becomes Volcanic Highland. An earthquake can wake a sleeping volcano.

## Plinian eruptions (off by default)

A large stratovolcano can wake for a great Plinian eruption instead of its usual one. In this release it never does so by itself: `stratoPlinianChance` is 0. Set it above 0 and that share of the wakings of a large stratovolcano (size 22 or more, its summit not yet blown off) are Plinian: 0.03 is about one in thirty, and a quarter as many in a rift. `/geology plinian` starts one whatever the setting says.

1. **Unrest**, 10 real minutes (`stratoPlinianUnrestMinutes`): the fumaroles surge, ash puffs from the crater, steam blasts throw rock, quake swarms come, and players are warned.
2. **Eruption**, 12 minutes: a narrow jet of gas from the crater, a column about 1,400 blocks high and an umbrella cloud about 2,400 blocks across, drawn out by the wind. The blast fells trees up to 150 blocks off, and the current runs about 2,000 blocks down the slopes.
3. **Bombs** land 120 to 1,200 blocks off. At `plinianBombAmount` 1 about 650 bombs strike the ground over six minutes, and about 2,300 more are only seen.
4. **Summit blast:** the summit is blown off for good, 30 to 40 blocks of it. Two minutes later a lava lake two blocks deep fills the bottom of the bowl. A volcano whose side has already collapsed does not lose its summit a second time.
5. **Afterwards** a short volcanic winter follows, a third as long and a third as cold as Yellowstone's (see [[Weather]]).

What the eruption did is saved with the world (`plinianAftermath`). Land nobody had loaded is given its burnt trees, ash and fallen forest when it loads, or in the background (`calderaBackgroundWork`).

**The far clock.** A large stratovolcano keeps counting its quiet once its ground has been loaded, even with nobody near. When its quiet runs out it may wake for a Plinian eruption if a player is within `stratoPlinianReach` blocks (4,000) to see it; otherwise the eruption passes unseen and leaves the world as it is. At 0 only a volcano whose ground is loaded counts down.

**Limits:**
- At least `stratoPlinianGapDays` (3) game days between two natural Plinian eruptions; those started by command do not count.
- The world must be at least `stratoPlinianMinWorldDays` (0) game days old, by the world's own clock: `/time set` does not move it on, and sleeping through the night does not skip it ahead.
- A Plinian eruption the volcano started itself can be stopped only from the server console. No player, operators included, can stop it or cut it off with another eruption.
- Only one large eruption runs at a time; Yellowstone waits for it to end.

## Fissure eruptions

A rift between continents, or a hot spot, can wake up the way Reykjanes did in 2023-24:

1. For about a day the ground swells and a swarm of small quakes thickens.
2. A dike of magma runs along the rift in minutes. Over it a narrow graben drops a block or two, and its edges crack open.
3. A fissure hundreds of blocks long opens in a curtain of fire. Its lava runs to low ground and pools.
4. The eruption gathers into a few vents that build small cinder cones, then stops. The lava sets into young basalt: full blocks, or thin Basalt Layers where it ran thin.

Lava stops short of lakes and rivers and cools there into a crust of basalt and obsidian with steam. Under a lake, the fissure blows steam and ash and leaves a tuff ring. Fissure eruptions are rare, happen only near players, and only one at a time. Tiltmeters and GPS stations see them coming.

<!-- image: 08-fissure-eruption.png -->

## Making your own

The **Volcano Igniter** (blaze powder, magma block, obsidian), set on a mountain top, hollows out a volcano under itself and erupts right away. Lit near the build height it builds a lower cone, and it works on wet and rough ground. When it cannot build, it says why: sea level, too much water, a hot spring, a geyser or another volcano's hot ground, rough ground, or the bottom of the world too near.

## A volcano left unfinished

A large volcano's summit is finished after the world makes the mountain, once a player has been near it. If one was left unfinished, `/geology repair` looks at the nearest large volcano and puts its summit right; if it is whole, it says so. Every player may use it, once every 10 seconds. The same check runs by itself when a player stands on such a volcano.

## Eruption settings (client)

Mods, FT's Geology, Config, **Eruptions**, or a key you set in Controls ("Eruption settings", unbound at first). The first eruption you see tells you where the page is, in one grey line. Three presets set four settings together:

| preset | small eruptions | cloud quality | budget | particle distance |
|---|---|---|---|---|
| Performance | particles | Low | 2 ms | 0.5 |
| Balanced (default) | particles | Medium | 4 ms | 1 |
| Quality | shaded cloud | High | 8 ms | 1.5 |

Client settings: `eruptionClouds` (the cloud and its lightning), `eruptionCloudQuality` (LOW, MEDIUM, HIGH or ULTRA; High costs about one and a half times Medium, Ultra four to five times), `eruptionCloudBudget` (the graphics card's time a frame the cloud may take, 4 ms; over it the cloud is drawn smaller), `smallEruptionClouds` (off: the two nearest small eruptions as particles), `eruptionDetailDistance` (0.25 to 2, default 1).

## Commands and settings

All `/geology` commands are for operators, except `/geology report` and `/geology repair`.

- `/geology field [strato|shield|caldera|fissure|island|atoll|active|dormant|extinct...] [tp]` finds the nearest large volcano.
- `/geology place strato|shield|caldera|fissure [medium]` builds one where you stand (not in a superflat world).
- `/geology fissure start|here`, then `next`, `info` and `stop`, runs a fissure eruption.
- `/geology plinian [seconds]` starts a Plinian eruption at the nearest large stratovolcano on land, optionally that many seconds in; `/geology plinian here [seconds]` plays one where you stand, leaving the land whole; `/geology plinian aftermath` finishes the land of a blown summit whose eruption was not kept with the world. Refused while another eruption runs.
- `/geology caldera_preview stop` stops eruptions started by command.
- `/geology repair` (every player): see above.
- Settings: `volcanoEruptions` (off: every volcano sleeps for good, the ones already in your world too), `volcanoDormantMinTicks`, `volcanoDormantMaxTicks`, `volcanoEruptTicks`, `volcanoLavaCoolSeconds` (how long a lava flow runs before its front freezes: higher for longer flows), `volcanoLavaBudget` (how much lava an eruption pours: more ground covered, not longer flows), `volcanoBombReach`, `largeVolcanoes`, `largeSummitLoadsGround`, `volcanoUnrest`, `pyroclasticFlows` (0 turns them off), `pyroclasticFlowReach`, `eruptionsFellTrees`, `volcanicGas`, `ashWeathering` (0.2), `ashLoadCollapsesRoofs`, `fissureEruptions`.
- Plinian settings: `stratoPlinianChance` (0), `stratoPlinianGapDays` (3), `stratoPlinianMinWorldDays` (0), `stratoPlinianReach` (4000), `stratoPlinianUnrestMinutes` (10), `plinianBombAmount` (1), `plinianAftermath`.

Advancement: **Fire Mountain**. The observatory instruments are on [[Instruments and Stations]].

See also: [[Yellowstone]], [[Earthquakes]], [[Hot Springs and Geysers]], [[Gases]], [[Weather]].
