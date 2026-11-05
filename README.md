<div align="center">

# Rocket Fuel

**A dual-cell Li-ion charging board with USB-C input, a 5 V power breakout and a USB data breakout.**

<p><img src="https://img.shields.io/badge/Complete%20-%20PCB%20fabricated%20and%20assembled-1a7f37" alt="Complete - PCB fabricated and assembled" height="20"></p>

<p><img src="https://img.shields.io/badge/KiCad-0969da" alt="KiCad" height="20"> <img src="https://img.shields.io/badge/Li-ion%20Charging-0969da" alt="Li-ion Charging" height="20"> <img src="https://img.shields.io/badge/USB-C-0969da" alt="USB-C" height="20"> <img src="https://img.shields.io/badge/Power%20Management-0969da" alt="Power Management" height="20"> <img src="https://img.shields.io/badge/PCB%20Design-0969da" alt="PCB Design" height="20"></p>

<img src="photos/12-finished-board-in-hand.jpg" width="880" alt="The finished board held up showing the rocket silkscreen and the project name">

</div>

---

## At a glance

|  |  |
|---|---|
| **Focus** | Custom PCB and power management |
| **Started** | October 2021 |
| **Status** | Complete - PCB fabricated and assembled |
| **Core hardware** | MCP73113 charge controller, PAM2401 boost converter, MAX6775 battery monitor, USB-C, dual Li-ion connectors |
| **Design tools** | Autodesk EAGLE, KiCad, Ultra Librarian, DigiKey BOM tool, hand assembly, magnifier inspection |
| **Scope** | Schematic, PCB layout, BOM, fabrication and assembly |

## Overview

Rocket Fuel is a custom charging board. It takes two Li-ion cells on two Molex connectors, charges them from a single USB-C input, and breaks the results out: a 5 V power output and the USB data lines, so the board can sit in the middle of a USB-C connection and act as a power source rather than a sink.

The power path is the whole design. An MCP73113 runs the charge cycle, a MAX6775XKA+ watches the cell, a PAM2401 boosts the cell voltage up to the 5 V rail, and a DMG9926 MOSFET with two Schottky diodes does the switching between the paths. A slide switch gives a hardware mode select.

The board was designed in KiCad, sent out for fabrication, and then assembled and inspected at component level with a magnifier. The distinctive part is the silkscreen: a rocket on the front with the project name, and a full component reference layout on the back.

### Goals

- Charge two Li-ion cells from a single USB-C input.
- Break out a clean 5 V supply so the board can power something else.
- Break out the USB data lines so the board can sit in the middle of a USB-C connection.
- Report the charge state on the board itself, with a charge LED and a power LED.
- Get a board home from the fab that actually works when it arrives.

### Planning and design

The power path was designed first, because it constrains the layout the most: USB-C in, charge and monitor the cells, boost the cell voltage up to the rail the breakouts need, and feed everything from one regulated rail.

The two cell connectors sit at opposite ends of the board, so each cell's wiring is short and the two channels do not run alongside each other.

The breakout signals come out on single test-point pads rather than on connectors, which keeps parts that would otherwise have to be fitted and then cut off.

The board outline and the silkscreen were drawn together, because the artwork has to fit around the components rather than the other way round.

The BOM was pulled from Digi-Key so every line is a real, orderable part.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Two separate cell connectors rather than one two-cell pack | Each cell can be fitted and removed on its own, and a two-cell pack does not have to be sourced to match. |
| MCP73113 for charging | A proper single-cell charge controller with the safety features that a Li-ion cell needs. |
| MAX6775XKA+ for cell monitoring | The state of the cell has to be known before the board drives anything from it. |
| PAM2401 boost converter | A Li-ion cell sits below the 5 V rail the breakouts need, so the voltage has to come up rather than down. |
| Break the signals out on test-point pads | A pad is enough to solder a wire to. A connector would have added cost and height for a signal that usually goes straight onto a wire. |
| Silkscreen artwork drawn on the board | The board is an object people pick up and look at, so it was designed to be seen. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| MCP73113-16SI/MF | Single-cell Li-ion charge controller, 10 DFN | 1 |
| MAX6775XKA+ | Multi-chemistry battery monitor, MXM-M package | 1 |
| PAM2401 | Adjustable 1 A boost converter, MSOP-8 | 1 |
| DMG9926USD-13 | N-channel MOSFET, 20 V, 8 A, SOP-8L | 1 |
| 22 uF ceramic capacitor | 0805, 6.3 V, X6S | 5 |
| Schottky diode | 3 A / 40 V, SMA | 2 |
| 0805 indicator LED | Charge and power indicators | 2 |
| 2.2 uH inductor | 3 A, shielded | 1 |
| USB-C receptacle | USB4110-GF-A, 24 pin, right angle | 1 |
| 2-pin Molex connector | Li-ion cell connector | 2 |
| Single-pad test point | Breakout pads for the 5 V rail, the USB data lines and the reference signals | 8 |
| 2-pin header | Auxiliary connection | 1 |
| Slide switch | SPDT, 200 mA, 30 V | 1 |
| Resistors | 0805: 100K x2, 750K x2, 5.11K x2, 150R x2, 1.15K, 1.82M, 1M, 3.2M | 12 |
| M3 mounting hole | Board mounting | 4 |

### Software and tools

This is a board-design project end to end, from the original schematic through the layout to the fabrication data and the hand assembly.

| Tool | Category | What it was used for |
|---|---|---|
| Autodesk EAGLE | EDA | The original schematic and board, later imported into KiCad - the rescue-symbol import in the project is the trail of that migration. |
| KiCad - Eeschema and Pcbnew | EDA | Schematic capture and PCB layout for the power path: USB-C in, the charge controller, the cell monitor, the boost converter and the switching between the two cells. |
| Ultra Librarian | EDA | Footprints and 3D models for the less common parts, so the physical outline of each package could be checked against the datasheet before layout. |
| DigiKey BOM tool | Fabrication | The bill of materials pulled from DigiKey, so every line was a real, orderable part and no substitutions were needed at assembly time. |
| Gerber, Excellon drill and SVG plotting | Fabrication | The fabrication set - Gerbers, drill files and drill maps for the fab, plus an SVG of every layer so the outline and the silkscreen artwork could be reviewed as drawings. |
| Magnifier | Test and measurement | Inspecting the assembled board - several joints looked acceptable but were not properly wetted. |
| Soldering station and hot air | Assembly | Hand assembly, including the DFN charge controller and the MXM battery monitor. |

### Build and testing

Design files, the fabricated boards arriving, assembly and inspection.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-pcb-layout.png" width="280" alt="KiCad PCB layout of the charging board, with the USB-C connector, the two cell connectors and the power section"><br><sub>PCB layout</sub></td>
<td width="33%" align="center"><img src="photos/02-schematic.png" width="280" alt="KiCad schematic of the power path: the USB-C input, the charge controller, the boost converter and the battery monitor"><br><sub>Schematic</sub></td>
<td width="33%" align="center"><img src="photos/03-front-silkscreen-render.png" width="280" alt="Render of the board's front face showing the rocket artwork and the project name"><br><sub>Front silkscreen</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/04-back-silkscreen-render.png" width="280" alt="Render of the board's back face showing the component references and the power section layout"><br><sub>Back silkscreen</sub></td>
<td width="33%" align="center"><img src="photos/05-pcb-layout-two-layer.png" width="280" alt="KiCad PCB layout showing the copper layers and the routing"><br><sub>PCB layout, layers</sub></td>
<td width="33%" align="center"><img src="photos/06-pcbs-in-the-tray-detail.jpg" width="280" alt="The fabricated boards in the tray, closer"><br><sub>Fabricated boards, detail</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/07-finished-boards-front-detail.jpg" width="280" alt="The finished boards showing the rocket silkscreen and the project name"><br><sub>Finished boards, front detail</sub></td>
<td width="33%" align="center"><img src="photos/08-finished-boards-component-detail.jpg" width="280" alt="The component side of the boards, closer"><br><sub>Component side, detail</sub></td>
<td width="33%" align="center"><img src="photos/09-fabrication-package-detail.jpg" width="280" alt="The fabrication package on the bench"><br><sub>Fabrication package, detail</sub></td>
</tr>
</table>
</div>

### Results

**What went well**

- The design went from schematic to fabrication with no board spins in between, which is unusual and was down to checking the footprint library before committing.
- Having the Digi-Key BOM in hand meant every part was orderable and no substitutions had to be made at assembly time.
- Inspecting the assembled board under a magnifier caught several joints that looked acceptable but were not properly wetted.
- The power path works: the board charges from USB-C and delivers a clean 5 V rail off the breakout pads.
- The silkscreen artwork survived fabrication cleanly and reads well on the finished board.

**What went wrong**

- The first assembly pass had a handful of cold joints that only showed up under magnification.
- Fitting the board meant working in a very tight space around the USB-C connector.
- There is no case, so the USB-C connector is exposed to every sideways knock.
- The breakout pads are not all labelled, so working out which pad carries which signal still means following the board.

**What I would change in the next iteration**

- Add a case so the USB-C connector and the board edges are protected.
- Bring both cells to a single revision with a mode switch that does something more useful.
- Add per-cell charge indication so it is obvious which cell is charging.
- Move the USB data breakout onto a proper connector.
- Publish a second revision with the test points replaced by headers.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-pcb-layout.png" width="280" alt="KiCad PCB layout of the charging board, with the USB-C connector, the two cell connectors and the power section"><br><sub>PCB layout</sub></td>
<td width="33%" align="center"><img src="photos/02-schematic.png" width="280" alt="KiCad schematic of the power path: the USB-C input, the charge controller, the boost converter and the battery monitor"><br><sub>Schematic</sub></td>
<td width="33%" align="center"><img src="photos/03-front-silkscreen-render.png" width="280" alt="Render of the board's front face showing the rocket artwork and the project name"><br><sub>Front silkscreen</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/04-back-silkscreen-render.png" width="280" alt="Render of the board's back face showing the component references and the power section layout"><br><sub>Back silkscreen</sub></td>
<td width="33%" align="center"><img src="photos/05-pcb-layout-two-layer.png" width="280" alt="KiCad PCB layout showing the copper layers and the routing"><br><sub>PCB layout, layers</sub></td>
<td width="33%" align="center"><img src="photos/06-pcbs-in-the-tray-detail.jpg" width="280" alt="The fabricated boards in the tray, closer"><br><sub>Fabricated boards, detail</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/07-finished-boards-front-detail.jpg" width="280" alt="The finished boards showing the rocket silkscreen and the project name"><br><sub>Finished boards, front detail</sub></td>
<td width="33%" align="center"><img src="photos/08-finished-boards-component-detail.jpg" width="280" alt="The component side of the boards, closer"><br><sub>Component side, detail</sub></td>
<td width="33%" align="center"><img src="photos/09-fabrication-package-detail.jpg" width="280" alt="The fabrication package on the bench"><br><sub>Fabrication package, detail</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/10-solder-joint-inspection-detail.jpg" width="280" alt="The magnified view of the solder joints"><br><sub>Solder joints, magnified</sub></td>
<td width="33%" align="center"><img src="photos/11-assembled-board-in-hand.jpg" width="280" alt="The assembled board held in the hand, showing the populated USB-C connector and the power components"><br><sub>Assembled board</sub></td>
</tr>
</table>
</div>

### Credits and references

- PCB designed in KiCad and fabricated with the gerbers and drill files from the project's own Images and Gerbers folders.
- The board was assembled and inspected by hand.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
