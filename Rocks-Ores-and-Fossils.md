## Rock layers

What lies underground follows the plate setting:

| setting | rock |
|---|---|
| platform (old, stable continent) | flat layers of sedimentary rock over a crystalline basement |
| fold belt | bands of gneiss and quartzite |
| volcanic arc | granite plutons, ash and lava |
| behind a trench | ophiolite: serpentinite and peridotite from the old ocean floor |
| rift | basin fill |
| ocean floor | basalt over gabbro and peridotite |

Where two settings meet, their rocks interleave in lenses. Cave walls stay mostly vanilla stone, with about 40% of the mod's rock in bands and bodies, and vanilla ores, caves, dripstone and lush caves are left as they are. On steep slopes and above the treeline you see bare rock, and it is the rock that really lies there.

**Twelve rocks:** travertine, rhyolite, gabbro, peridotite, serpentinite, schist, gneiss, slate, marble, quartzite, shale and chert. Each has polished, slab, stairs and wall forms. Chert sometimes drops flint. There are also volcanic black sand, volcanic ash, sinter, oil sandstone and the thin **Basalt Layer** left by thin lava.

**Soil follows the rock and the climate:** red laterite over basalt where it is hot and wet, pale rendzina over limestone, podzol over granite where it is cool and wet, and gritty grus where it is hot and dry. The colour is under the grass, so you see it in cuttings, banks and river cuts.

<!-- image: rock-layers.png -->

## Ores where geology puts them

Ores come in bodies laid out on a coarse grid from the seed, so a vein carries on from one chunk to the next:

| deposit | where | what |
|---|---|---|
| **Porphyry copper** | under volcanic arcs | chalcopyrite core, pyrite halo, quartz veins; malachite and azurite near the old water table |
| **Orogenic gold** | collision belts | gold-bearing quartz reefs; skarns with emerald or lapis in marble |
| **Massive sulfide** | rifts | pyrite lenses with chalcopyrite cores |
| **Fault gouge** | transform faults | galena, pyrite and quartz |
| **Hydrothermal veins** | faults and hot ground | cinnabar near the surface |
| **Coal and ironstone** | foreland and rift basins | the only place coal forms |
| **Kimberlite pipes** | old continental cores | diamonds deep down |
| **Magnetite** | gabbro and serpentinite | iron |
| **Native copper** | rift and hot spot basalt flows | copper sheets |

The mod's minerals (pyrite, chalcopyrite, malachite, azurite, quartz vein, cinnabar, galena) drop vanilla raw materials.

**Prospecting:** hit an ore mineral with the Geologist's Hammer. It names the deposit it belongs to and finds the richest ore within 16 blocks around and 48 blocks down: how much, which way and how deep. A trail of sparkles leads toward it. Advancement: **Follow the Pyrite**.

## Ores from other mods

- **One ore per metal** (`unifyOres`, on): when several mods add the same metal (tin, lead, silver, nickel, zinc, uranium, aluminium), new chunks keep one mod's ore. The order is `minecraft`, `alltheores`, `create`, `immersiveengineering`, `electrodynamics`, `mekanism`, `thermal` (`oreUnifyOrder`).
- **Geological placement** (`geologicalModOres`, off by default) puts other mods' ores in their geological homes. Tin, tungsten and lithium go in greisen veins on granite. Zinc, lead and fluorite go in platform limestone. Bauxite forms under hot, wet plateaus, nickel over peridotite and chromite in ophiolite with the platinum metals. Titanium, monazite and thorium lie in old beach sand, salt and potash in desert basins, and uranium in sandstone.

## Fossils (with Jurassic Reborn)

In the mod's world types, Jurassic Reborn's fossils, amber and gypsum stop appearing everywhere and are placed by geology instead:

- bone beds (several animals of one age) in the sedimentary rock of basins, never in granite, gneiss or basalt;
- sea creatures in shale and limestone, land animals in sandstone and red beds;
- ages in order, the oldest just above the crystalline basement;
- plant fossils in shale over coal, amber over young coal, nests now and then in Cretaceous layers.

Operators: `/geology find fossils [tp]`.

## Removed mods

When a mod is taken out of a world, its blocks that look like rock, ore, crystal or soil turn into the rock around them instead of air (`removedModBlocksToRock`). `/geology fillvoids [radius]` closes small holes left before that. Only run it where the removed mod's blocks were, as it cannot tell those holes from ones a player dug.

Operators: `/geology column` shows the section from the surface to bedrock, with deposits and the water table.

See also: [[Instruments and Stations]], [[Plates and Terrain]].
