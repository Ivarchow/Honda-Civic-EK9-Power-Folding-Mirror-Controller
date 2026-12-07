# Honda Civic EK9 Power-Folding Mirror Controller

A custom electronic controller for operating the power-folding mirrors on a Honda Civic EK9.

This project includes the controller PCB design, Proteus schematic, manufacturing files, bill of materials, and assembly instructions. The controller uses button inputs to change the motor polarity and fold or unfold the mirrors.

## Project Overview

The PCB connects to the vehicle's power and ground, a fold/unfold button, and the left and right mirror motor harnesses. The assembly guide covers enclosure preparation, PCB mounting, terminal wiring, and identification of the motor harness pins.

## Features

- Controls the fold and unfold movement of both mirrors.
- Uses `PB-` and `PB+` button inputs to control motor polarity.
- Provides separate motor outputs for the left and right mirror harnesses.
- Includes PCB fabrication files, a Proteus project, and a bill of materials.
- Includes an illustrated assembly guide and operation video.

## Hardware

| Item | Function |
|---|---|
| Controller PCB | Connects the power supply, button, and mirror motor outputs |
| Push button | Sends fold/unfold commands through `PB-` and `PB+` |
| Mirror motor harnesses | Connect the left and right mirror motors to the controller |
| Enclosure and cable glands | House the PCB and route the wiring |

Refer to the PCB labels and the assembly guide for the terminal connections. Do not rely on wire colors alone.

## Repository Structure

```text
Honda-Civic-EK9-Power-Folding-Mirror-Controller/
│
├── Hardware/
│   ├── BOM/
│   ├── Gerbers/
│   ├── How tos/
│   └── Schematic/
│
├── Documentation/
│   └── PCB_ASSEMBLY_GUIDE.md
│
├── Images/
│
└── README.md
```

## Development and Build Resources

- **Proteus Design Suite** – Schematic and PCB project files.
- **PCB fabrication files** – Gerber and drill outputs are in `Hardware/Gerbers/`. Use the included read-me file to check the complete manufacturing file set.
- **Bill of materials** – See [`Hardware/BOM/BOM PFM.pdf`](Hardware/BOM/BOM%20PFM.pdf).
- **Assembly instructions** – Follow the [PCB assembly guide](Documentation/PCB_ASSEMBLY_GUIDE.md).
- **Fabrication and enclosure how-tos** – See [`Hardware/How tos/`](Hardware/How%20tos/).

## Project Status

The hardware files and assembly guide are available in this repository. Review the schematic, BOM, PCB markings, and wiring instructions before building or installing the controller.

## Licensing

- **Hardware designs** in `Hardware/` are licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0). See [`Hardware/LICENSE`](Hardware/LICENSE).
- **Documentation**, including this README and the assembly guides, is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0), where applicable. See [`Documentation/LICENSE`](Documentation/LICENSE).

Under CERN-OHL-S-2.0, if you modify the covered hardware design and distribute the modified design or a product based on it, you must make the corresponding complete source available under the same or a compatible license and provide recipients with the source or its location, as applicable. The license also requires retaining its notices and identifying modifications. Private modifications that are not distributed do not, by themselves, require publication. See [`Hardware/LICENSE`](Hardware/LICENSE) for the full terms.

## Disclaimer

This is a DIY automotive electronics project. Incorrect wiring or installation can damage vehicle components. Disconnect power during assembly, verify polarity and connections before testing, and use appropriate electrical protection for the installation.
