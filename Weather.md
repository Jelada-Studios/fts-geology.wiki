## Regional rain

Rain no longer falls on the whole world at once. It comes with storms that drift on the wind, and there are three kinds:

| kind | size | how long |
|---|---|---|
| showers, some with thunder | a few hundred blocks | pass within an hour |
| fronts | a few thousand blocks | rain for most of a day |
| broad rains | wide | hang on for days or weeks in a wet spell |

Each region has its own wet and dry spells lasting days to weeks. Snow, filling cauldrons and lightning only happen under a storm.

<!-- image: 14-storm.png -->

**Highs and lows** a few thousand blocks across drift with the prevailing wind, and the wind turns around them. Storms gather in the lows, so a falling barometer means rain is coming.

**How much rain a place gets** depends on where it is: from under 200 mm a year to 3,000 mm. Coasts are wetter than the interior, a range facing the wind is wettest of all, and the land behind it lies in a rain shadow. Operators can see a place's yearly rain with `/geology storms climate`.

**Rain follows the place.** How much falls follows the place's yearly rainfall and how hard it is raining at the time. A storm rains more on the slopes facing the wind and less in their rain shadow, and a big river rises with the storms over its catchment.

## Rain on the ground

- **Puddles** form only where the water cannot run off: if there is lower ground within two blocks, no puddle forms.
- **Mud** dries out again.
- **Salt fields:** farmland watered from the sea takes up salt, and its crops grow less and less until rain or fresh water washes it out (`seaWaterSalty`).
- **Floods and ponds are off by default** since 0.12.0: `riverFloods` (a river over its banks in hard rain on soaked ground) and `rainPondsInHollows` (rain standing as ponds in closed hollows). A config file made by an older version keeps its own values.

## Seasons

With Serene Seasons, rainfall follows a climate type:

| climate | wettest time |
|---|---|
| Mediterranean | wet winter, dry summer |
| monsoon | summer |
| oceanic | autumn |
| continental | late spring |
| tropical | its own wet and dry seasons |

Summers bring showers and winters long fronts. Rivers rise and fall with the seasons (`seasonalRivers`, see [[Water and Soil]]). The new `seasonalHighWater` (off) also lays a river's seasonal high water over its banks.

On the mountains of the mod's own worlds the snow line comes down through autumn and winter and goes back up through spring and summer (`seasonalSnow`). Snow builds up only while it falls, a layer at a time, never all at once.

## Volcanic winter

After Yellowstone erupts (see [[Yellowstone]]), its ash veil spreads over the world: a brown-grey sky that never rains, dim daylight, no sun, moon or stars, a few degrees colder. It is thick for 4 game days and thin for 25 more (`ashVeilThickDays`, `ashVeilThinDays`). Then the volcanic winter follows.
- It lasts three years (`volcanicWinterYears`). The cold builds over the first five days, is hardest through the first third, then dies away. A year is Serene Seasons' year, or 96 days without it (`volcanicWinterDaysPerYear`).
- At its hardest it is 18 degrees colder at the caldera (`volcanicWinterCooling`, 0 to 25) and 2.5 degrees colder far off. Rain turns to snow within about 2,000 blocks of the caldera on plains and about 5,000 in forest, and everywhere in taiga and the mountains.
- Crops slow down: at 7 degrees colder they grow at 37% of their pace, at 2.5 degrees at 78%, never under 30% (`volcanicWinterCropSlowdown`). Crops under glass or by a hot spring or a hot radiator are not slowed.
- A large stratovolcano's own Plinian eruption brings a lesser winter, a third as long and a third as cold (see [[Volcanoes]]).
- The client draws a light haze in the sky (`volcanicWinterHaze`, client setting).

**Snow and ice** (`volcanicWinterSnowSettles`):
- **With Serene Seasons** the winter's snow settles and water freezes, and Serene Seasons' own thaw clears them as the cold goes. The mod reads its settings: if Serene Seasons' snow and ice or its melting is off, or the Overworld is not one of its dimensions, nothing settles, since nothing would clear it.
- **Without Serene Seasons** the mod lays the snow itself and clears it again, a layer at a time round the players, while the winter runs and for as long again after it. It never clears the snow a place has by its own climate, nor snow it saw a player place, and of ice only the top of frozen water.
- With the setting off, nothing settles and the snow is only drawn falling.

**Tough As Nails** feels the winter (`tanVolcanicWinter`): one step colder for every 7 degrees of the winter's cold (`tanWinterStepDegrees`), two at the most. At the default cooling that is two steps within about 5,000 blocks of the caldera and one within about 20,000. It is not felt deep underground.

Operators: `/geology winter` shows the winter where you stand; `/geology winter start [years]` starts one centred where you stand, `/geology winter skip <days>` moves it on and `/geology winter stop` ends it. `/geology ashveil [clear]` shows or ends the ash veil.

## In the sky

- Heavy cumulus and front cloud sit over storms, drift with the wind and can be seen from far away. Elsewhere, fair-weather cumulus.
- Lightning flashes inside the cloud, and thunder arrives a second later for every 340 blocks of distance.
- When it really rains, the sky closes over.
- Rain slants with the wind, up to about 20°, splashes where it lands and drips from eaves and leaves. On the windward side it gets a block under the roof edge.
- On a mountain: under the cloud base it rains, inside the cloud there is pale fog and drizzle, and above it the sky is clear over a sea of cloud.
- The air holds water vapour too. On still nights it fills up and fog lies in low ground until the morning sun. Humid afternoons can break into thunderstorms, and a long rain dries the air out.

![Rain cloud closing over a mountain forest](images/mountain-rain.jpg)

## Other mods and commands

- `/weather rain` and `/weather thunder` bring a storm over the players, and `/weather clear` (or sleeping through the night) clears the sky.
- Other mods asking whether it rains get the answer for their own spot. Tough As Nails does not wet you in the sun, and bees do not head home at noon because of a storm somewhere else.
- Shader packs (Oculus) draw the rain themselves and get the full rain value when it really rains.
- By rivers, rain and river foam are drawn at about half the cost they were.
- The mod plays vanilla's rain sound. The **FT's Geology: Feel the Nature** addon adds recorded rain and wind.
- With TerraFirmaCraft, regional rain is off and TFC's own climate runs.
- Operators: `/geology storms` (the weather here), `storms climate`, `storms spawn <strength> [radius]`, `storms wind <speed> <toward>`.
- Settings: `regionalRain`, `rainAmount`, `rainStrength`, `stormLength`, `stormSize`, `seaWaterSalty`, `riverFloods` (off), `rainPondsInHollows` (off), `seasonalRivers`, `seasonalHighWater` (off), `seasonalSnow`; client: `stormClouds`, `rainSlant`, `shaderOvercast`.
- Volcanic winter settings: `volcanicWinterYears` (3), `volcanicWinterCooling` (18), `volcanicWinterDaysPerYear` (96), `volcanicWinterCropSlowdown` (0.09), `volcanicWinterSnowSettles`, `tanVolcanicWinter`, `tanWinterStepDegrees` (7); client: `volcanicWinterHaze`.

The weather station is on [[Instruments and Stations]].

See also: [[Water and Soil]], [[Mountains and Landmarks]], [[Yellowstone]], [[Volcanoes]].
