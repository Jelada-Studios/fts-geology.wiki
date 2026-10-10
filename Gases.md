## Air, block by block

Wherever the air is not plain air, the mod tracks nine gases block by block: nitrogen, oxygen, carbon dioxide, water vapour, methane, hydrogen, carbon monoxide, hydrogen sulfide and sulfur dioxide.

Gas flows from high to low pressure, mixes, rises or sinks by its weight, thins out under the open sky and burns. Cells where nothing changes go to sleep, so a still cave costs nothing. The whole system can be turned off with `gases` in `fts_geology-gases.toml`.

## Where gas comes from

| gas | where |
|---|---|
| **Firedamp** (methane) | in closed voids next to coal seams, in new chunks. Mining coal releases more, and deep coal can burst out in a sudden outburst. |
| **Carbon dioxide** | sinks into hollows and pits. It also lies in volcanic craters and on the floors of closed limestone caves. |
| **Volcanic gas** | active volcanoes give off carbon dioxide and some sulfur gases, and hot springs a little hydrogen sulfide. |
| **Swamp gas** | methane from swamps. |
| **Natural gas** | the gas caps of oil fields, some of them sour with hydrogen sulfide. See [[Gas Machines and Oil]]. |
| **Methane seeps** | where ophiolite rock comes to the surface, on bare rock, burning like the Chimaera (Yanartaş) in Turkey. Relight one with flint and steel. |

Cave air slowly trades with the air outside (`caveAirExchangeDays`).

## What it does to you

- **Low oxygen and carbon dioxide** make you short of breath and slow, then weak, dizzy and blind, and after half a minute they start to hurt.
- **Carbon monoxide** builds up in your blood.
- **Hydrogen sulfide and sulfur dioxide** are poisons. A smell of rotten eggs is your hint.
- **Methane** burns when it makes up about a twentieth of the air. A torch, a spark or a fire sets the whole pocket off. A lantern does not, like a miner's safety lamp. Mining in flammable air can strike sparks.

## Burning gas

An explosion is a flame front moving from cell to cell, about four times faster through hydrogen, and it leaves its burnt gases behind.

Gas that is too rich to burn does not explode. It burns where it meets the air. Open a cave or room full of gas at its top, or drill straight down into a gas cap, and light the mouth: a flame stands there, metres high and roaring, for as long as gas comes up. It burns what stands in it, melts snow and heats a thermoelectric generator. As air gets into a room, its gas thins until the flame burns back inside and the room explodes. A block over the mouth smothers the flame, and a big blast beside it blows it out. Hydrogen burns with a pale, almost invisible flame.

![A standing flame over a gas well at night](images/16-standing-flame.jpg)

Flint and steel lights the best mixture within a block of where you click, and tells you when the gas is too lean or too rich.

## Equipment

- **Gas Detector:** oxygen, flammability, CO, H₂S and CO₂ on the action bar, with an alarm while it is in your inventory.
- **Optical Gas Imaging Camera:** shows gas as a coloured cloud.
- **Gas Mask** with an **Activated Carbon Filter:** filters CO, H₂S and SO₂. It does not help against low oxygen or carbon dioxide.
- **Breathing Apparatus (SCBA):** brings its own oxygen and works underwater. Refill it from a tank or machine holding oxygen.

Masks from Pollution of the Realms, Create Big Cannons, HBM and Mekanism also filter.

<!-- image: gas-camera.png -->

## Commands

Operators:
- `/geology gas info [pos]` and `/geology gas sum <radius>` read the air;
- `gas add <gas> <moles>` and `gas fill <gas> <percent> <radius>` put gas into it;
- `gas ignite`, `gas clear [radius]`, `gas flames`, `gas stats`.

See also: [[Gas Machines and Oil]], [[Volcanoes]], [[Rivers, Lakes and Karst|Rivers-Lakes-and-Karst]].
