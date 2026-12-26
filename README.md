# ARC-Controller-Mini

<p align="center">
  <strong>ARC SERIES</strong><br>
  <em>A modular robotics controller built around the ESP32-S3.</em>
</p>

<img width="1000" height="700" alt="Screenshot 2026-12-25 191546" src="https://github.com/user-attachments/assets/3a16f6d6-1bd3-4a27-b0c8-c5fde7394560" />


ARC-Controller-Mini is a compact, four-layer robotics controller PCB designed for small mobile robots and experimental mechatronics projects. It is based on an ESP32-S3 module and brings motor control, servo outputs, encoder inputs, battery monitoring, and expansion connections onto one board.

## Features

- ESP32-S3-WROOM-1-N8R8 controller module
- Four brushed DC motor outputs, implemented using two DRV8833 dual H-bridge drivers
- Two servo signal/power connectors
- Four quadrature encoder interfaces
- USB-C connection for development and USB communication
- Wi-Fi and Bluetooth through the ESP32-S3
- Separate external motor-power input
- 2-cell (2S) battery monitoring and protection circuitry based on the TI BQ76907
- Four-layer PCB; 2 oz copper


## Power architecture

The design separates the battery/protection domain, the system logic domain, the servo supply, and the external motor supply.

- **Battery:** Designed around a 2S pack. The board does not charge the battery.
- **Battery charging:** Use a suitable external 2S balance charger with cell-level monitoring and protection.
- **External motor supply:** Separate regulated DC input for the DRV8833 motor drivers. The current design target is 2.7–10.8 V.
- **Servos:** Dedicated regulated servo rail is planned for the two servo connectors.
- **Logic:** ESP32-S3 and supporting logic use regulated low-voltage rails.

Do not connect supplies outside their documented voltage and polarity limits. See [Safety](Documentation/Safety.md).
