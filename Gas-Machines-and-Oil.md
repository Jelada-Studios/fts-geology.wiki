## Machines

All of these have their own tab in the creative menu and their recipes in the recipe book.

| machine | what it does |
|---|---|
| **Gas Pipe** | carries gas between machines and tanks |
| **Gas Tank** | stores gas and keeps it when broken. A tank against a machine feeds it or fills from it, and two tanks side by side share. |
| **Gas Valve / Burner** | lets gas out, or burns it as a jet |
| **Gas Compressor** | pumps gas into a tank, up to 50 atm |
| **Gas Separator** | pulls one gas out of a mixture |
| **Gas Sensor** | gives a redstone signal; seven modes (flammability, low oxygen, CO, H₂S, CO₂, SO₂, pressure) |
| **Ventilation Fan** | blows about 2 m³ of air a second; clears firedamp from mines |
| **Biogas Digester** | turns organic matter into biogas (60% methane, 39.5% CO₂, 0.5% H₂S) |
| **Electrolyser** | splits water with FE: hydrogen out of the top, oxygen out of the back |
| **Gas Engine** | burns methane or hydrogen for FE at 35% efficiency. Air comes in at the front and exhaust goes out of the top. |
| **Gas Heater** | a 3 kW room heater burning hydrogen, methane or biogas. It vents through a pipe on top, or into the room, and shuts itself off below 18% oxygen. |

Right-click a machine to open its **panel**: energy, tank pressure, a coloured bar of the gases inside, where gas goes in and out, and buttons for the valve, the separator's gas and the sensor's mode. If a machine sits idle, the panel tells you why in red. Holding a gas pipe or a detector marks each machine's ports.

<!-- image: gas-panel.png -->

## Using the gas

- **Furnaces:** point a lit burner at a furnace, smoker or blast furnace, or run a pipe into it, and it cooks without coal while it has something to cook. Methane, biogas and hydrogen all work, and a gas-fired furnace makes no smoke.
- **Create:** a lit burner facing up under a Create boiler heats it like a blaze burner, superheated at full gas. A **Crankshaft** on the gas engine turns Create shafts (see [[Power]]).
- **Tough As Nails:** a lit gas heater warms you like a campfire.
- **Electrodynamics:** the engine gives 120 V. The electrolyser, compressor, separator and fan take 120 V and refuse anything higher.

A simple hydrogen setup: water → **Electrolyser** (powered with FE) → pipe → **Gas Tank** → **Gas Valve / Burner** → furnace.

## Oil and gas fields

Fields lie in sedimentary basins, the same ones that hold coal: domes of sandstone under a cover of shale, in newly generated ground. Each dome holds gas at the top, then sandstone soaked with oil, then water at the bottom.

- Drill into the gas cap and gas spurts out at the pressure of its depth. Any solid block plugs it, and a valve takes it into a pipe. Some fields are sour, with hydrogen sulfide.
- Put a **Wellhead** on a well casing that reaches the oil, and the field's own pressure lifts crude oil: about three buckets a minute from a fresh, rich field, less as it runs down. All wells on a field draw from the same stock. Gas dissolved in the oil comes out of a side pipe, or into the air.
- **Crude Oil** is its own fluid (`forge:crude_oil`). Other mods' refineries take it, and Create Diesel Generators finds oil only above these fields. A bucket also burns in a furnace for as long as one and a half coal blocks.
- Breaking oil sandstone lets out a little gas. A field being drained gets small quakes, more as it empties.

<!-- image: wellhead.png -->

**Natural hydrogen:** under land where ophiolite mantle rock lies tens of blocks down, there is now and then a lens of hydrogen, like the Bourakebougou field in Mali. Drilled into, it spurts pure hydrogen, which burns at the well mouth with a pale, almost invisible flame.

## Commands

Operators:
- `/geology find oil [tp]` (also gives the depth of the oil and gas cap) and `/geology find hydrogen [tp]`;
- `/geology gas tap` opens a shaft into the gas cap below;
- `/geology oil spend <share>` drains the field below;
- `/geology gas panel <pos>`.

See also: [[Gases]], [[Power]], [[Rocks, Ores and Fossils|Rocks-Ores-and-Fossils]].
