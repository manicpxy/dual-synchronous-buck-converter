# Dual Synchronous Buck Converter (LM5143-Q1)

A 4-layer, automotive-grade **dual independent synchronous buck converter** designed in KiCad 10, built around the Texas Instruments **LM5143-Q1** controller. Each of the two outputs is separately adjustable from **1 V to 20 V** and delivers up to **15 A / 250 W**, for **500 W total** from one board.

![3D render](images/3d_render.gif)

## Key specifications

| Parameter | Value |
|---|---|
| Input voltage (VBUS) | Up to **25 V** (board rated for 30 A input current; the LM5143-Q1 needs at least 3.5 V to start) |
| Outputs | **2 independent** channels (VOUT1, VOUT2) |
| Output voltage range | **1 V – 20 V** per channel, set with an onboard trim pot (RV1 / RV2). Output must be below input |
| Output current | **15 A** per channel |
| Output power | **250 W per channel**, 500 W combined |
| Switching frequency | 440 kHz as built (set by R16 on the RT pin); can be raised **up to 2 MHz** by changing R16, since the LM5143-Q1 supports switching frequencies up to 2.2 MHz |
| Controller | TI LM5143-Q1 (AEC-Q100), independent dual mode (MODE = GND) |
| Power stage | 4 × Infineon IPC50N04S5L-5R5 40 V N-MOSFETs (synchronous high and low side per channel) |
| Inductors | 2.3 µH per channel |
| Current sensing / protection | 4 mΩ shunt per channel, overcurrent trip set at 15 A |
| Light-load mode | Diode emulation (DEMB tied to AGND) |
| Indicators | LEDs for VBUS, VOUT1 and VOUT2 |
| PCB | 4 layers (F.Cu, In1.Cu, In2.Cu, B.Cu), 101.2 mm × 89.1 mm |

## Schematic

![Main schematic](images/schematic_main.png)

![Input/output capacitors, connectors and indicators](images/schematic_caps_connectors.png)

Running at a higher switching frequency (up to 2 MHz) lets you use a smaller inductor and fewer output capacitors, but switching losses rise. Re-check the inductor value, current-sense settings and loop compensation (COMP network) whenever you change R16.

Each channel has its own input bank (3 × 10 µF + 4 × 10 nF) and output bank (5 × 47 µF + 0.1 µF). The output voltage is set by a feedback divider with a trim pot (100 kΩ top resistor, trim pot plus 2.2 kΩ bottom resistor), so each rail can be adjusted on the bench without swapping parts.

## PCB layout

![PCB layout](images/pcb_layout.png)

- Large copper pours for VBUS, SW1/SW2, VOUT1/VOUT2 and PGND to carry 15 A per channel and 30 A input.
- Power entry pads: VBUS + GND at the bottom edge; VOUT1 and VOUT2 + GND on each side.
- A 13-pin header brings out EN1, EN2, PG1, PG2, VOUT1 and VOUT2 sense, VCC, VCCX, VBUS and PGND for control and monitoring.

## Interface (J5, 13-pin header)

| Signal | Function |
|---|---|
| EN1 / EN2 | Enable for channel 1 / 2 (100 kΩ pull-ups on board) |
| PG1 / PG2 | Power-good outputs (100 kΩ pull-ups on board) |
| VOUT1 / VOUT2 | Output voltage monitoring |
| VCC / VCCX | Controller bias rail / external bias input |
| VBUS, PGND | Input supply and ground |

## Repository contents

```
BuckConverter.kicad_pro        KiCad project
BuckConverter.kicad_sch        Schematic
BuckConverter.kicad_pcb        PCB layout
BuckConverter.kicad_prl        Project local settings
BuckController.kicad_sym       Custom LM5143-Q1 symbol library
sans.kicad_sym                 Custom symbol library
fp-lib-table / sym-lib-table   Project library tables (all paths relative to the project)
Buck_Converter_IC.pretty/      LM5143-Q1 footprint
Mosfet-buck.pretty/            IPC50N04S5L-5R5 MOSFET footprint
inductor_2.3uH.pretty/         2.3 µH inductor footprint
Connector.pretty/              Power connector pad footprint
LM5143QRWGRQ1.stp              3D model: LM5143-Q1
IPC50N04S5L5R5ATMA1.stp        3D model: MOSFET
Inductor.stp                   3D model: inductor
Gerber files/                  Fabrication outputs (Gerbers + drill files + job file)
Gerber files.zip               Same Gerbers zipped, ready to upload to a PCB fab
images/                        Renders, schematic and layout images
```

## Opening the project

1. Install [KiCad 10](https://www.kicad.org/download/) or newer.
2. Clone the repo and open `BuckConverter.kicad_pro`.

All custom footprints and 3D models are referenced through `${KIPRJMOD}`, so they load straight from the repo with no extra library setup. Standard parts (0603/1210 passives, SOD-323 diodes, 0805 LEDs, Bourns 3296W trim pots, the pin header) use the stock KiCad libraries and 3D models that ship with KiCad.

## Fabrication

Upload `Gerber files.zip` to any PCB fab (JLCPCB, PCBWay and so on) as a **4-layer** board.

## Author

Designed by **Deeptesh Jyoti Roy** at Vicharaka.
