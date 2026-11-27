Players get their information from instruments. All mod commands are for operators, except `/geology report` and `/geology repair`, which every player may use.

## Hand tools

**Geologist's Hammer** (2 iron ingots, 2 sticks). Right-click rock to see its class (volcanic, plutonic, sedimentary, metamorphic), how it formed and the layers under it in real metres. Hit an ore mineral to prospect for the deposit nearby (see [[Rocks, Ores and Fossils|Rocks-Ores-and-Fossils]]). Right-click soil and it also says how fast crops grow there (see [[Water and Soil]]).

**Density reading** (new in 0.12.0). Crouch and right-click rock or soil with the hammer. It surveys the ore within 40 blocks round and 64 down, kind by kind (precious metal and gems, base metal, iron, coal), each graded from a trace to very rich, with where most of it lies and how deep. It also names a large ore body within 160 blocks. It is coarser than prospecting a mineral, and tells you where to start digging.

**Gold Pan** (new in 0.12.0; 2 iron nuggets over an iron ingot). Use it on shallow water over sand or gravel. It keeps the heavy grains a stream carries down from ore further up it: gold below a quartz reef, green malachite below a porphyry copper, fewer the farther down you are. The pan says how far up the stream the source lies and which way. What else is in the pan tells you the rock the stream drains. A spot gives less each time it is panned.

**Field Notebook** (new in 0.12.0; book, string and coal or charcoal). Carry it and it takes down every kind of rock and mineral the hammer names, with where you first struck it, the finds (a deposit prospected, an ore body, gold in the pan, a density reading that found something) and the quakes you feel. Right-click it to read it.

**Fault Compass** (4 copper ingots, amethyst shard). Shows your plate, its speed (cm a year) and direction, and the nearest boundary: its type, direction, distance, how fast it closes or opens and how fast it shears. It tells you whether the fault is locked (storing strain) or creeping. In a trench across a fault it reads the fault's past (see [[Earthquakes]]).

**Core Drill.** Hold it on the ground for two seconds and it drills 64 blocks. You get a **Core Sample** listing each layer with its real thickness, each deposit by how it formed, the water table and the soil moisture. A cave shows as a gap. A core through a large ore body (from 0.11.3) also says where the body starts and ends and how much of it is ore. Right-click the sample to read it again.

**Geothermal Probe.** Reads the heat flow (°C per km) and how well the ground suits a volcano, a geyser field or a hot spring. It tells you whether a well here would reach a hot water reservoir, how deep, and what a turbine on it would give; if the well would pay, steam rises from the ground. It also points to the nearest hot ground and reads soil water and groundwater depth. Near a volcano it reads the ground swelling and warns of carbon dioxide.

**Geological Map** (map, amethyst shard, copper ingot). It fills in as you carry it:
- rock classes: red volcanic, pink granite, purple metamorphic, yellow sandstone, grey shale and chert, light blue limestone and marble, green ophiolite, sand for alluvium;
- faults as coloured lines (orange collision, red subduction, cyan rift, magenta transform), with arrows for plate motion and hatching over active fault zones;
- large volcanoes and landmark mountains marked.

It can be framed and copied.

<!-- image: geology-map.png -->

## Seismograph

Right-click it to open the drum:
- the last minute of paper in three components (vertical, north-south, east-west);
- where the station is and how noisy it is;
- a log with the newest quake at the bottom.

From each quake it reads the distance (from the S minus P time), the magnitude and the direction of the first motion. Sneak and click to post the log in chat. Click with paper to print it as a book, or with a blank map to print the drum trace.

- It records quakes up to 4,000 blocks away, even ones you do not feel. On rock, underground and away from footsteps it hears the smallest ones.
- It logs volcanic swarms and eruptions separately and keeps two months of records.
- The siren sounds for M6 and up, a chime for smaller quakes. Its redstone signal is full through a warning, and as strong as the shaking while the ground shakes.

![The seismograph's drum during a quake](images/09-seismograph.jpg)

**Seismic network:** three or more seismographs that record the same quake work out where it was, and how deep if it was among them. Once two stations catch the first wave, everyone about to be shaken hard gets a countdown.

## Weather station

There are six instruments, each its own block: **Barometer** (pressure and its 3-hour trend), **Anemometer** (wind in knots and its direction; the cups spin), **Hygrometer**, **Rain Gauge** (mm an hour and the day's total), **Thermometer** and **Soil Moisture Probe**. Right-click to read one, or read it with a comparator (0 to 15). The barometer, hygrometer and thermometer can also hang on a wall.

A **Weather Station Terminal** reads the instruments within 12 blocks, above and below it too, and keeps a day's record. Its tabs are Now, Charts, Forecast, Fields and Stations:
- the forecast covers three days: rough with a barometer alone, good with all six instruments;
- with a soil probe it advises on fields: when to water, when to wait for rain, frost, and dry days for the harvest.

![The weather station terminal](images/15-weather-terminal.jpg)

## Station network

Every terminal and seismograph joins one network. Whoever built a station, or an operator, can name it on its own screen. A terminal's Stations tab lists them all on a map and opens any of them from afar: a seismograph live, a terminal as it last read.

The Stations tab can also set the seismographs that read the last quake in the order the P wave reached them: the first in gold, the others with how many seconds later ("+x.x s"). A button switches between **By distance** and **By arrival**. Under the map it shows the last quake the network read, its magnitude, how long ago, and how many stations read it.

## Volcano observatory

- **Tiltmeter:** ground tilt in microradians, rising toward the volcano.
- **GPS Station:** plate drift in mm a year, and how many centimetres the volcano has lifted the ground.
- **Gas Meter:** CO₂ and SO₂ in ppm.

Each reads the volcano's alert level: **GREEN** normal, **YELLOW** restless, **ORANGE** eruption likely, **RED** erupting or about to. The seismograph also keeps an hourly volcano record: swelling, swarm count, and whether it is rising.

## Readings by command

For operators and server consoles:
- `/geology tan [player]`: what Tough As Nails makes of the air round you (or round that player): the shelter, how much of it is volcanic stone, the radiators in sight, warm ground near geysers and springs, and a volcanic winter's cold. See [[Geothermal Heating and Building|Geothermal-Heating-and-Building]].
- `/geology heating`: the heat exchangers loaded, the radiators kept hot, and how much work the networks have taken; with Serene Seasons, how often crops by hot radiators were kept in season.
- `/geology fertile`: whether the extra growth ticks on volcanic soil are on, and what they have done so far (see [[Water and Soil]]).
- `/geology station read <pos>`: a weather station terminal's instruments and what they read now, on one line.

## Field guide and advancements

The **Geological Field Guide** (book + copper ingot) has 56 pages in ten chapters, from the landscape to the commands.

The **Field Geology** advancement tab has 22 advancements: Field Geology, Reading the Rocks, Colours in the Pan, Ore Underfoot, Field Notes, Follow the Pyrite, Core Sample, Struck Ore, On the Line, On the Paper, Safety First, Felt It, The Big One, Quicksand, Slope Failure, Hot Ground, Earth Power, Old Faithful, Fire Mountain, Geological Survey, Roof of the World and Three Summits.

See also: [[Earthquakes]], [[Weather]], [[Volcanoes]].
