<div align="center">

# Rocket Fuel

**A custom mechanical keyboard PCB with per-key indicators, USB-C and on-board Li-ion power.**

<p>![Complete%20-%20PCB%20fabricated%20and%20assembled](https://img.shields.io/badge/Complete%20-%20PCB%20fabricated%20and%20assembled-1a7f37) &nbsp; ![Little%20Project](https://img.shields.io/badge/Little%20Project-0969da)</p>

<p>![KiCad](https://img.shields.io/badge/KiCad-0969da) ![Mechanical%20Keyboard](https://img.shields.io/badge/Mechanical%20Keyboard-0969da) ![USB-C](https://img.shields.io/badge/USB-C-0969da) ![Li-ion](https://img.shields.io/badge/Li-ion-0969da) ![PCB%20Design](https://img.shields.io/badge/PCB%20Design-0969da)</p>

<img src="photos/12-finished-board-in-hand.jpg" width="880" alt="The finished board held up showing the rocket silkscreen and the project name">

</div>

---

## At a glance

|  |  |
|---|---|
| **Category** | Little Project &middot; Custom PCB and input device |
| **Started** | October 2021 |
| **Status** | Complete - PCB fabricated and assembled |
| **Core hardware** | Custom PCB, hot-swap switch sockets, USB-C, MCP73113 charger, PAM2401 boost |
| **Design tools** | KiCad, PCB assembly, inspection with a magnifier |
| **Scope** | Schematic, PCB layout, BOM, fabrication and assembly |

## Overview

Rocket Fuel is a custom mechanical keyboard PCB. It carries a grid of switch sockets driven from an ESP32 module, per-key red and green indicators, a USB-C connection, and a full on-board power path for a single Li-ion cell - charging over USB with an MCP73113, monitoring the cell with a MAX67755 and stepping the cell up to the rail the electronics need with a PAM2401 boost converter.

The board was designed in KiCad, sent out for fabrication, and then assembled and inspected at component level with a magnifier. The distinctive part of the board is the silkscreen: a rocket on the front with the project name, and a full component reference layout on the back.

### Goals

- Design and fabricate a complete custom keyboard PCB from scratch.
- Provide per-key indication without dedicating a microcontroller pin to each key.
- Run the board from a single Li-ion cell while still charging over USB-C.
- Get a board home from the fab that actually works when it arrives.

### Planning and design

The power path was designed first, because it constrains the layout the most. USB-C in, charge and monitor the cell, boost the cell voltage up to the rail the rest of the board needs, and feed everything from one regulated rail.

The indicator LEDs are arranged in pairs and driven through the same shift-register chain that scans the switches, which keeps the whole indicator system off the microcontroller's pins.

The board outline and the silkscreen were drawn together, because the artwork has to fit around the components rather than the other way round.

The BOM was pulled from Digi-Key so every line is a real, orderable part.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Full Li-ion power path on the keyboard board | A keyboard that runs off USB-C alone leaves the battery as an afterthought. Putting charging, monitoring and boost on the board makes it genuinely portable. |
| MCP73113 for charging | A proper single-cell charge controller with the safety features that a Li-ion cell needs. |
| MAX67755 for cell monitoring | The firmware needs to know the cell state to warn before it drops out. |
| PAM2401 boost converter | A Li-ion cell sits below the rail the indicators and the module need, so the voltage has to come up rather than down. |
| Silkscreen artwork drawn on the board | A keyboard is a desk object that people look at. The board is designed to be seen. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Slide switches | SPDT, 200 mA, 30 V | 20 |
| Red indicator LEDs | 0805 SMD, diffused | 25 |
| Green indicator LEDs | 0805 SMD, diffused | 25 |
| MCP73113 | Single-cell Li-ion charge controller, 10 DFN | 15 |
| MAX67755 | Multi-chemistry battery monitor, SC70-5 | 10 |
| PAM2401 | Adjustable 1 A boost converter, 8 MSOP | 15 |
| USB4110-GF-A | USB-C receptacle, 24 pin, right angle | 20 |
| DMG9926 | N-channel MOSFET, 20 V, 8 A, SOP-8L | 10 |
| CMSH3-40MA | Schottky diode, 40 V, 3 A, SMA | 20 |
| Inductor | 2.2 uH, 3 A, shielded | 10 |
| PicoBlade cables | 2-pin, for the indicator and key wiring | 12 |
| Resistors and capacitors | 0805 passives | as listed |

### Build and testing

Design files, the fabricated boards arriving, assembly and inspection.

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-pcb-layout.png" width="93" alt="KiCad PCB layout showing the switch grid, the USB-C connector and the power section"><br><sub>PCB layout</sub></td>
<td width="3100%" align="center"><img src="photos/02-schematic.png" width="93" alt="KiCad schematic with the power section, the microcontroller, the USB interface and the indicator LEDs"><br><sub>Schematic</sub></td>
<td width="3100%" align="center"><img src="photos/03-front-silkscreen-render.png" width="93" alt="Render of the board's front face showing the rocket artwork and the project name"><br><sub>Front silkscreen</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/04-back-silkscreen-render.png" width="93" alt="Render of the board's back face showing the component references and the power section layout"><br><sub>Back silkscreen</sub></td>
<td width="3100%" align="center"><img src="photos/05-pcb-layout-two-layer.png" width="93" alt="KiCad PCB layout showing the copper layers and routing"><br><sub>PCB layout, layers</sub></td>
<td width="3100%" align="center"><img src="photos/06-pcbs-in-the-tray-detail.jpg" width="93" alt="The fabricated boards in the tray, closer"><br><sub>Fabricated boards, detail</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/07-finished-boards-front-detail.jpg" width="93" alt="The finished boards showing the rocket silkscreen and the project name"><br><sub>Finished boards, front detail</sub></td>
<td width="3100%" align="center"><img src="photos/08-finished-boards-component-detail.jpg" width="93" alt="The component side of the boards, closer"><br><sub>Component side, detail</sub></td>
<td width="3100%" align="center"><img src="photos/09-fabrication-package-detail.jpg" width="93" alt="The fabrication package on the bench"><br><sub>Fabrication package, detail</sub></td>
</tr>
</table>
</div>

### Results

**What worked**

- The design went from schematic to fabrication with no board spins in between, which is unusual and was down to checking the footprint library before committing.
- Having the Digi-Key BOM in hand meant every part was orderable and no substitutions had to be made at assembly time.
- Inspecting the assembled board under a magnifier caught several joints that looked acceptable but were not properly wetted.
- The on-board power path works: the board runs from its cell and charges from USB-C at the same time.
- The silkscreen artwork survived fabrication cleanly and reads well on the finished board.

**What did not work**

- The first assembly pass had a handful of cold joints that only showed up under magnification.
- Fitting the board with its indicator LEDs meant working in a very tight space around the USB-C connector.
- There is no case, so the USB-C connector is exposed to every sideways knock.
- The key grid and the indicator grid are on the same board, so the board has to be sized for the keyboard layout rather than for the electronics.

**What I would change in the next iteration**

- Add a case so the USB-C connector and the board edges are protected.
- Move to a design with a mounted microcontroller module so the ESP32 can be replaced.
- Consider splitting the power path onto a separate small board if the battery option proves troublesome.
- Add per-key RGB rather than the current single-colour indicators.
- Redesign around a smaller footprint once the electronics are settled.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-pcb-layout.png" width="93" alt="KiCad PCB layout showing the switch grid, the USB-C connector and the power section"><br><sub>PCB layout</sub></td>
<td width="3100%" align="center"><img src="photos/02-schematic.png" width="93" alt="KiCad schematic with the power section, the microcontroller, the USB interface and the indicator LEDs"><br><sub>Schematic</sub></td>
<td width="3100%" align="center"><img src="photos/03-front-silkscreen-render.png" width="93" alt="Render of the board's front face showing the rocket artwork and the project name"><br><sub>Front silkscreen</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/04-back-silkscreen-render.png" width="93" alt="Render of the board's back face showing the component references and the power section layout"><br><sub>Back silkscreen</sub></td>
<td width="3100%" align="center"><img src="photos/05-pcb-layout-two-layer.png" width="93" alt="KiCad PCB layout showing the copper layers and routing"><br><sub>PCB layout, layers</sub></td>
<td width="3100%" align="center"><img src="photos/06-pcbs-in-the-tray-detail.jpg" width="93" alt="The fabricated boards in the tray, closer"><br><sub>Fabricated boards, detail</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/07-finished-boards-front-detail.jpg" width="93" alt="The finished boards showing the rocket silkscreen and the project name"><br><sub>Finished boards, front detail</sub></td>
<td width="3100%" align="center"><img src="photos/08-finished-boards-component-detail.jpg" width="93" alt="The component side of the boards, closer"><br><sub>Component side, detail</sub></td>
<td width="3100%" align="center"><img src="photos/09-fabrication-package-detail.jpg" width="93" alt="The fabrication package on the bench"><br><sub>Fabrication package, detail</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/10-solder-joint-inspection-detail.jpg" width="93" alt="The magnified view of the solder joints"><br><sub>Solder joints, magnified</sub></td>
<td width="3100%" align="center"><img src="photos/11-assembled-board-in-hand.jpg" width="93" alt="The assembled board held in the hand, showing the populated USB-C connector and the microcontroller module"><br><sub>Assembled board</sub></td>
</tr>
</table>
</div>

### Credits and references

- PCB designed in KiCad and fabricated with the gerbers and drill files from the project's own Images and Gerbers folders.
- The board was assembled and inspected by hand.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
