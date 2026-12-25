# System Architecture

**Project:** ARC-Controller-Mini  
**Status:** Design in progress

## Functional blocks

### Controller

The main controller is an ESP32-S3-WROOM-1-N8R8 module. It is intended to handle robot control, communication, encoder feedback, and peripheral interfaces.

### DC motor control

Two TI DRV8833 dual H-bridge drivers provide four brushed-DC motor outputs. The drivers use a separate external motor supply rather than drawing motor power from the logic rail.

The DRV8833 operating supply range used as the design target is 2.7–10.8 V. Actual usable motor current depends on motor stall current, current-limit configuration, PCB copper, thermal design, and operating conditions.

### Servo outputs

Two servo connectors are provided. A dedicated regulated 5 V servo rail is planned. Servo peak and stall current, regulator capability, connector rating, and thermal performance must be verified together.

### Encoder interfaces

Four connectors are provided for quadrature encoder signals. The intended interface is for 3.3 V logic. Do not connect 5 V push-pull signals directly to ESP32-S3 GPIOs.

### Battery monitoring and protection

A TI BQ76907-based circuit is used for 2S battery monitoring and protection. The battery negative/protection domain is identified as BAT_GND; the protected system return is SYS_GND. These domains must remain isolated except through the intended protection circuit.

The current-sense shunts and protection MOSFET arrangement must be checked against the final schematic and the component datasheets before fabrication.

### USB and logic power

USB-C is intended for development and USB communication. USB-derived power and battery-derived system power must not back-feed each other. The final power-selection implementation must be verified against the released schematic.

## Power domains

| Domain | Intended role |
|---|---|
| Battery pack | 2S battery input |
| BAT_GND | Battery-side reference for monitoring/protection |
| SYS_GND | Protected system return and logic reference |
| EXT_M_V+ | Independent motor-driver supply input |
| SERVO_5V | Regulated servo supply |
| Logic 3.3 V | ESP32-S3 and low-voltage peripherals |
| USB_3V3 | USB-derived logic supply path, subject to final power-path validation |

## Design constraints

- Do not bridge BAT_GND and SYS_GND with copper pours, stitching vias, test equipment, or external wiring.
- Keep high-current paths short and thermally robust.
- Use Kelvin connections for current-sense shunts.
- Keep switching regulator hot loops compact.
- Maintain the ESP32-S3 antenna keepout according to the module layout guidance.
- Route USB D+/D− as a controlled-impedance differential pair using the actual manufacturer stackup.

## Validation still required

The architecture is not a substitute for the final schematic. Confirm all nets, pin assignments, component values, and power-path behaviour against the current design files before fabrication.
