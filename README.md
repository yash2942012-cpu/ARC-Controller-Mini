# ARC-Controller-Mini

<p align="center">
  <strong>ARC SERIES</strong><br>
  <em>A modular robotics controller built around the ESP32-S3.</em>
</p>

> **Development status:** Prototype in progress. This repository documents the design; it is not yet a validated or production-ready hardware release.

## Overview

ARC-Controller-Mini is a compact, four-layer robotics controller PCB designed for small mobile robots and experimental mechatronics projects. It is based on an ESP32-S3 module and brings motor control, servo outputs, encoder inputs, battery monitoring, and expansion connections onto one board.

## Planned features

- ESP32-S3-WROOM-1-N8R8 controller module
- Four brushed DC motor outputs, implemented using two DRV8833 dual H-bridge drivers
- Two servo signal/power connectors
- Four quadrature encoder interfaces
- USB-C connection for development and USB communication
- Wi-Fi and Bluetooth through the ESP32-S3
- Separate external motor-power input
- 2-cell (2S) battery monitoring and protection circuitry based on the TI BQ76907
- Four-layer PCB; 2 oz copper is the current design target

Features and electrical limits remain subject to schematic, layout, thermal, and bench validation.

## Power architecture

The design separates the battery/protection domain, the system logic domain, the servo supply, and the external motor supply.

- **Battery:** Designed around a 2S pack. The board does not charge the battery.
- **Battery charging:** Use a suitable external 2S balance charger with cell-level monitoring and protection.
- **External motor supply:** Separate regulated DC input for the DRV8833 motor drivers. The current design target is 2.7–10.8 V.
- **Servos:** Dedicated regulated servo rail is planned for the two servo connectors.
- **Logic:** ESP32-S3 and supporting logic use regulated low-voltage rails.

Do not connect supplies outside their documented voltage and polarity limits. See [Safety](Documentation/Safety.md).

## Hardware documentation

| Resource | Description |
|---|---|
| [Hardware files](Hardware/README.md) | Expected schematic, PCB, BOM, and manufacturing-file locations |
| [Architecture](Documentation/Architecture.md) | Functional blocks and power-domain overview |
| [Safety notes](Documentation/Safety.md) | Battery, motor, and bring-up precautions |
| [Images](Images/README.md) | PCB renders, layout screenshots, and ARC branding |
| [Firmware](Firmware/README.md) | Firmware status and planned structure |

## Repository structure

```text
ARC-Controller-Mini/
├── Documentation/
│   ├── Architecture.md
│   └── Safety.md
├── Firmware/
│   └── README.md
├── Hardware/
│   └── README.md
├── Images/
│   └── README.md
├── .gitignore
└── README.md
```

## Development roadmap

- [x] Initial PCB architecture and component selection
- [x] Initial component placement and first routing pass
- [ ] Complete schematic and PCB design review
- [ ] Validate battery protection and gate-drive behaviour
- [ ] Verify current capacity, copper geometry, and thermal performance
- [ ] Complete ERC/DRC and manufacturing review
- [ ] Prototype fabrication and assembly
- [ ] Bench testing under controlled conditions
- [ ] Publish verified design files, BOM, and test results
- [ ] Develop and document firmware

## Important design status

The design has a 20 A continuous battery-current target, but that target has **not** been established as a safe operating rating. The complete current path—including connectors, fuse, shunts, MOSFETs, copper pours, vias, and thermal conditions—must be validated before the board is operated at high current.

No Gerbers, production BOM, or tested firmware are being represented as released until they are added and verified.

## Contributing

This project is being developed iteratively. Until a hardware revision is formally released, treat schematics, PCB layouts, and specifications as work in progress. Please open an issue to discuss bugs, design questions, or proposed improvements.

## License

A license has not yet been selected. Until a license file is added, no permission to reuse, modify, or distribute the project should be assumed.
