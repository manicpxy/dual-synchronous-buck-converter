<div align="center">

# Dual Synchronous Buck Converter

**Automotive-grade, dual-output 500 W buck converter built around the TI LM5143-Q1**

[![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB](https://img.shields.io/badge/PCB-4--layer-2E7D32)](#pcb-layout)
[![Controller](https://img.shields.io/badge/Controller-LM5143--Q1-CC0000?logo=texasinstruments&logoColor=white)](https://www.ti.com/product/LM5143-Q1)
[![Power](https://img.shields.io/badge/Output-2%20%C3%97%20250%20W-F57C00)](#specifications)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<table>
  <tr>
    <td align="center"><img src="docs/images/render_front.jpg" width="380" alt="Front render"><br><sub>Top side</sub></td>
    <td align="center"><img src="docs/images/render_back.jpg" width="380" alt="Back render"><br><sub>Bottom side</sub></td>
  </tr>
</table>

</div>

Two fully independent synchronous buck regulators on one 101 × 89 mm board. An input of up to **25 V** is converted into two outputs, each adjustable from **1 V to 20 V** and rated for **15 A / 250 W**.

## Contents

- [Highlights](#highlights)
- [Specifications](#specifications)
- [Block diagram](#block-diagram)
- [Design calculations](#design-calculations)
- [Schematic](#schematic)
- [PCB layout](#pcb-layout)
- [Connectors and pinout](#connectors-and-pinout)
- [Getting started](#getting-started)
- [Build and test results](#build-and-test-results)
- [Repository structure](#repository-structure)
- [License](#license)

## Highlights

- **Two independent outputs:** each is set with its own trim pot (1–20 V), and each has its own enable and power-good signal.
- **500 W total:** 15 A per channel, with a 30 A rated input path.
- **Automotive-grade parts:** AEC-Q100 LM5143-Q1 controller and Infineon automotive MOSFETs (IPC50N04S5L-5R5).
- **Configurable switching frequency:** 440 kHz as built, can be raised up to 2 MHz with one resistor (R16).
- **Protection:** cycle-by-cycle peak current limiting with hiccup mode via 4 mΩ shunts, and diode emulation for light-load efficiency.
- **Interleaved:** the two channels switch 180° out of phase, which reduces input ripple current.
- **Status LEDs** for VBUS, VOUT1 and VOUT2.

## Specifications

| Parameter | Value |
|---|---|
| Input voltage (VBUS) | Up to **25 V**, 30 A input path (the LM5143-Q1 needs at least 3.5 V to start) |
| Outputs | 2 independent channels (VOUT1, VOUT2) |
| Output voltage | **1 V – 20 V** per channel, set by trim pot (RV2 → VOUT1, RV1 → VOUT2); output must be below input |
| Output current | **15 A** per channel |
| Output power | **250 W** per channel, 500 W combined |
| Switching frequency | **440 kHz** as built (R16 = 49.9 kΩ); can be raised **up to 2 MHz** by changing R16 |
| Controller | TI LM5143-Q1, independent dual mode (MODE = GND) |
| Power stage | 4 × Infineon IPC50N04S5L-5R5, 40 V N-MOSFET (high side and low side per channel) |
| Inductors | 2.3 µH per channel |
| Current sense | 4 mΩ shunt per channel (R5, R17) |
| Light-load mode | Diode emulation (DEMB tied to AGND) |
| Input capacitance | 3 × 10 µF + 4 × 10 nF per channel |
| Output capacitance | 5 × 47 µF + 0.1 µF per channel |
| PCB | 4 layers (F.Cu, In1.Cu, In2.Cu, B.Cu), 101.2 mm × 89.1 mm |

## Block diagram

```mermaid
flowchart LR
    VIN["VBUS input<br/>up to 25 V · 30 A"]
    CTRL["LM5143-Q1<br/>dual controller<br/>440 kHz to 2 MHz"]

    subgraph CH1["Channel 1"]
        direction LR
        Q1["Q3 / Q4<br/>MOSFET half-bridge"] --> L1["L2<br/>2.3 µH"] --> S1["R5<br/>4 mΩ shunt"] --> C1["5 × 47 µF"]
    end

    subgraph CH2["Channel 2"]
        direction LR
        Q2["Q1 / Q2<br/>MOSFET half-bridge"] --> L2["L1<br/>2.3 µH"] --> S2["R17<br/>4 mΩ shunt"] --> C2["5 × 47 µF"]
    end

    VIN --> Q1
    VIN --> Q2
    CTRL -- "HO1 / LO1" --> Q1
    CTRL -- "HO2 / LO2" --> Q2
    S1 -. "CS1 · FB1" .-> CTRL
    S2 -. "CS2 · FB2" .-> CTRL
    C1 --> V1["VOUT1<br/>1–20 V · 15 A · 250 W"]
    C2 --> V2["VOUT2<br/>1–20 V · 15 A · 250 W"]
```

## Design calculations

<details open>
<summary><b>Output voltage</b></summary>

The LM5143-Q1 regulates FB to a 0.6 V reference:

$$V_{OUT} = 0.6\,\text{V}\left(1 + \frac{R_{top}}{R_{bottom}}\right)$$

- R_top = 100 kΩ (R19 for VOUT1, R23 for VOUT2)
- R_bottom = 2.2 kΩ (R20 / R21) in series with the trim pot (RV2 / RV1)

Setting 20 V needs R_bottom ≈ 3.1 kΩ, and setting 1 V needs R_bottom ≈ 150 kΩ.
</details>

<details open>
<summary><b>Switching frequency</b></summary>

The oscillator is set by the resistor from RT to AGND (R16). The datasheet's two points (10 kΩ → 2.2 MHz, and 49.9 kΩ → 440 kHz on this board) follow roughly:

$$R_{RT}\,[\text{k}\Omega] \approx \frac{22\,000}{f_{SW}\,[\text{kHz}]}$$

So about **11 kΩ gives 2 MHz**. Use Equation 1 in the LM5143-Q1 datasheet for the exact value. At higher frequency you can use a smaller inductor and fewer output capacitors, but switching losses rise. Re-check the inductor, current-sense settings and COMP network whenever you change R16.
</details>

<details open>
<summary><b>Inductor ripple</b></summary>

$$\Delta I_L = \frac{V_{OUT}\left(1 - \frac{V_{OUT}}{V_{IN}}\right)}{L \cdot f_{SW}}$$

Example, 24 V → 12 V with L = 2.3 µH at 440 kHz: **ΔI_L ≈ 5.9 A peak-to-peak**, about 40 % of the 15 A rated current.
</details>

<details open>
<summary><b>Current limit</b></summary>

$$I_{peak} = \frac{V_{CS(th)}}{R_S} = \frac{73\,\text{mV}}{4\,\text{m}\Omega} \approx 18.3\,\text{A}$$

Subtracting half the ripple (≈ 3 A) puts the overcurrent trip at about **15 A DC output current** per channel.
</details>

## Schematic

![Main schematic](docs/images/schematic_main.png)

![Input/output capacitors, connectors and indicators](docs/images/schematic_caps_connectors.png)

## PCB layout

<p align="center">
  <img src="docs/images/pcb_layout.png" width="600" alt="PCB layout">
</p>

- Wide copper pours for VBUS, SW1/SW2, VOUT1/VOUT2 and PGND carry 15 A per channel and 30 A at the input.
- The input enters at the bottom edge (VBUS + GND), and each output exits on its own side (VOUTx + GND).
- A 4-layer stack-up (F.Cu, In1.Cu, In2.Cu, B.Cu) adds copper area for the high-current paths.
- The 13-pin header along the top edge brings out control and monitoring signals.

<p align="center">
  <img src="docs/images/3d_render.gif" width="480" alt="Rotating 3D render">
</p>

## Connectors and pinout

**Power pads**

| Connector | Pin 1 | Pin 2 |
|---|---|---|
| J2 (input) | PGND | VBUS |
| J3 (output 1) | PGND | VOUT1 |
| J4 (output 2) | PGND | VOUT2 |

**J5: 13-pin control header**

| Pin | Signal | Pin | Signal |
|:-:|---|:-:|---|
| 1 | VCCX (external bias input) | 8 | VOUT2 (sense) |
| 2 | VBUS | 9 | VOUT1 (sense) |
| 3 | EN2 | 10 | PG2 (power good, ch 2) |
| 4 | PGND | 11 | VCC (controller bias) |
| 5 | PGND | 12 | EN1 |
| 6 | PGND | 13 | PG1 (power good, ch 1) |
| 7 | PGND | | |

The EN and PG lines have 100 kΩ pull-ups on the board.

## Getting started

1. Install [KiCad 10](https://www.kicad.org/download/) or newer.
2. Clone the repo:
   ```bash
   git clone https://github.com/manicpxy/dual-synchronous-buck-converter.git
   ```
3. Open `hardware/BuckConverter.kicad_pro`.

All custom symbols, footprints and 3D models load from the repo through `${KIPRJMOD}`, so no library setup is needed. Standard passives, diodes, LEDs, trim pots and the pin header use the stock KiCad libraries.

**To order boards,** upload `fabrication/BuckConverter-gerbers.zip` to any PCB fab as a 4-layer board.

## Build and test results

Coming soon: photos of the assembled board, efficiency curves, and oscilloscope captures of the switch node, output ripple and load-step response.

## Repository structure

<details>
<summary>Show file tree</summary>

```
.
├── hardware/
│   ├── BuckConverter.kicad_pro     KiCad project
│   ├── BuckConverter.kicad_sch     Schematic
│   ├── BuckConverter.kicad_pcb     PCB layout
│   ├── BuckConverter.kicad_prl     Project local settings
│   ├── fp-lib-table                Project footprint libraries
│   ├── sym-lib-table               Project symbol libraries
│   ├── libraries/
│   │   ├── BuckController.kicad_sym    LM5143-Q1 symbol
│   │   ├── sans.kicad_sym              Custom symbols
│   │   ├── Buck_Converter_IC.pretty/   LM5143-Q1 footprint
│   │   ├── Mosfet-buck.pretty/         IPC50N04S5L-5R5 footprint
│   │   ├── inductor_2.3uH.pretty/      2.3 µH inductor footprint
│   │   └── Connector.pretty/           Power connector pads
│   └── 3d-models/
│       ├── LM5143QRWGRQ1.stp
│       ├── IPC50N04S5L5R5ATMA1.stp
│       └── Inductor.stp
├── fabrication/
│   ├── gerbers/                    Gerbers, drill files, job file
│   └── BuckConverter-gerbers.zip   Same, zipped for upload to a fab
├── docs/
│   └── images/                     Renders, schematics, layout
├── LICENSE
└── README.md
```
</details>

## License

This project is released under the [MIT License](LICENSE).
