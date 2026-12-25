# Firmware

Firmware for ARC-Controller-Mini has not yet been added.

## Planned firmware responsibilities

- ESP32-S3 initialization and board diagnostics
- Four DC motor channels
- Two servo outputs
- Four quadrature encoder inputs
- Battery telemetry and fault reporting
- USB serial/debug interface
- Wi-Fi/Bluetooth communication

## Before firmware release

Firmware pin assignments must be taken from the final reviewed schematic, not inferred from earlier PCB drafts. Confirm reserved ESP32-S3 module pins, boot-strapping pins, USB pins, and peripheral conflicts before publishing a board pin map.
