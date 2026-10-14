## Rock layers

What lies underground follows the plate setting:

| setting | rock |
|---|---|
| platform (old, stable continent) | flat layers of sedimentary rock over a crystalline basement |
| foreland (in front of a range) | shale, chert and marble beds, folding more as they near the range |
| fold belt | folded layers: gneiss and schist in the core, schist, quartzite and marble further out, slate at the edge (from 0.11.3: upright folds along the range, steep limbs) |
| volcanic arc | granite plutons, ash and lava |
| behind a trench | ophiolite: serpentinite and peridotite from the old ocean floor |
| rift | basin fill |
| ocean floor | basalt over gabbro and peridotite |

Where two settings meet, their rocks interleave in lenses. Cave walls stay mostly vanilla stone, with about 40% of the mod's rock in bands and bodies, and vanilla ores, caves, dripstone and lush caves are left as they are. On steep slopes and above the treeline you see bare rock, and it is the rock that really lies there.

Five settings under `[terrain]` shape the layers (all 1 by default; from 0.11.2): `layerThickness` makes beds and bands thicker or thinner, `layerTilt` sets how steeply a fold belt's bands and a foreland's beds dip (0 lays them flat), `plutons` how much granite and diorite intrudes from below (0 none), `dikes` how close the gabbro dikes of a rift's shoulders stand (0 none), and `contactWander` how far contacts between rocks wander (0 makes them straight). They apply to chunks generated after the change, so set them before exploring: in an explored world new ground meets old at a seam.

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
| **Coal and ironstone** | foreland, rift and inland basins | seams in shale; from 0.11.3 the coal measures, a seam every twelve blocks of the cover |
| **Kimberlite pipes** | old continental cores | diamonds deep down |
| **Magnetite** | gabbro and serpentinite | iron |
| **Native copper** | rift and hot spot basalt flows | copper sheets |

The mod's minerals (pyrite, chalcopyrite, malachite, azurite, quartz vein, cinnabar, galena) drop vanilla raw materials.

**Coal where coal forms** (from 0.11.3, `coalWhereItForms`): in the mod's world types vanilla's coal keeps to the basins, in their shale, slate and stone; outside them only slate holds it. Mountain cores, granite, lavas and the sea floor have none, so look for coal in the lowlands in front of the ranges and in rifts. New chunks of every world.

**Prospecting:** hit an ore mineral with the Geologist's Hammer. It names the deposit it belongs to and finds the richest ore within 16 blocks around and 48 blocks down: how much, which way and how deep. A trail of sparkles leads toward it. Advancement: **Follow the Pyrite**.

**Soil sampling** (from 0.11.3): hit soil, sand or gravel with the hammer. It reads the metals weathered up from ore below, against their normal level, and tells you which way they rise.

## Ore bodies at the surface (from 0.11.3)

New worlds of the mod's world types also get a few large bodies that reach the ground, where you can find them and follow them:

- **Porphyry copper** on volcanic arcs over granite: a stock 40 to 70 blocks across and deeper than it is wide. Its core is copper porphyry cut by quartz veinlets, with a pyrite shell round it. The top has rotted to a rusty **gossan** in brown, orange and yellow, stained green and blue where the copper turned to malachite and azurite. You can see it across a valley.
- **Gold-bearing quartz reefs** in collision belts: a white quartz sheet 2 to 4 blocks thick, standing almost upright for 120 to 220 blocks. Gold lies in shoots of gold-bearing quartz, and the gneiss or schist beside a shoot is specked with gold.

A body only replaces rock, so soil and grass hide it. Look on crags, cliffs, gullies and bare high slopes; the bodies sit where the ground is most broken.

**Follow the pieces.** Streams below a body carry **float** (small stones of it lying on the banks and bars) for up to 600 blocks, fewer the farther down. Below a reef there is **gold-bearing gravel** in the beds. Pieces also lie on the slopes round a body.

**What the tools say.** Hit a body's rock and the hammer gives its size and where its richest ore lies, which way and how deep; on a reef, which way it runs and how long it is. Hit float or gold gravel and it tells you what it came from, about how far up the stream, and where that is as the crow flies. A core drilled through a body shows where it starts and ends and how much of it is ore.

| block | drops |
|---|---|
| gold-bearing quartz, gold-specked gneiss and schist | raw gold (iron pickaxe; Fortune works) |
| copper porphyry, malachite and azurite rock | raw copper (stone pickaxe) |
| pyrite rock | iron nuggets |
| gossan | sometimes an iron nugget |
| gold-bearing gravel | gravel and gold nuggets |
| copper float, gold float | raw copper, gold nuggets |

Silk Touch gives the block itself. `oreOutcrops` (on) turns the bodies off for new chunks. Operators: `/geology find porphyry` and `/geology find reef`.

<!-- image: gossan.png, reef.png -->

## Ores in the mod's rocks (from 0.11.3)

Vanilla's ores take the look of the rock they sit in, the way Spelunkery does it for granite and andesite, where they form in that rock in nature:

| rock | ores |
|---|---|
| schist | gold, emerald, iron, copper |
| gneiss | iron, gold, lapis, copper |
| slate | coal (anthracite), gold, iron |
| shale | coal, iron, copper |
| quartzite | gold, iron (banded iron) |
| chert | iron |
| marble | lapis, emerald (skarn) |
| gabbro | iron (magnetite), copper |
| peridotite | diamond, copper |
| serpentinite | iron, redstone |
| rhyolite | gold, copper, redstone |

They drop what vanilla's ore drops, with Fortune, Silk Touch and experience, and need the same pickaxe. Redstone ones glow when touched. They count as ores everywhere (`minecraft:<metal>_ores`, `forge:ores/<metal>`). Any other ore in these rocks stays the stone one, and travertine holds none. New chunks of every world; `rockOres` (on) turns it off.

With Spelunkery, vanilla's ore veins only go into stone, deepslate and Spelunkery's rocks. From 0.11.3 they go into the mod's rocks too, as into stone.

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
