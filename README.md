# ARC-Controller-Mini

<p align="center">
  <strong>ARC SERIES</strong><br>
  <em>A modular robotics controller built around the ESP32-S3.</em>
</p>

<img width="1000" height="700" alt="Screenshot 2026-12-25 182647" src="https://github.com/user-attachments/assets/ed92c00b-9474-47fd-95e2-cbb66a793902" />


**ARC-Controller-Mini is a compact, four-layer robotics controller PCB designed for small mobile robots and experimental mechatronics projects. It is based on an ESP32-S3 module and brings motor control, servo outputs, encoder inputs, battery monitoring, and expansion connections onto one board.**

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

## PCB Preview

<img width="1000" height="700" alt="Screenshot 2026-12-25 182647" src="https://github.com/user-attachments/assets/ed92c00b-9474-47fd-95e2-cbb66a793902" />

<img width="1000" height="700" alt="Screenshot 2026-12-25 184256" src="https://github.com/user-attachments/assets/6fe93f24-4854-4faa-98ad-fb1e7ec1d840" />

## Schematic

<img width="2502" height="1802" alt="Schematic_ARC-Controller_2026-12-25" src="https://github.com/user-attachments/assets/a575f036-05cd-4391-83c2-f063a395eac9" />

## PCB Layout

<img width="1000" height="700" alt="Screenshot 2026-12-26 091944" src="https://github.com/user-attachments/assets/f20b4e53-1252-40cc-b39a-31f374b84774" />

### Top Layer

<img width="1000" height="700" alt="Screenshot 2026-12-26 092026" src="https://github.com/user-attachments/assets/2157a917-3a43-4d2f-a1e5-2abe8783a5fe" />

### Inner 1 (GND Plane)

<img width="1000" height="700" alt="Screenshot 2026-12-26 092141" src="https://github.com/user-attachments/assets/a93e114e-7d55-4779-b815-4447ab54f482" />

### Inner 2

<img width="1000" height="700" alt="Screenshot 2026-12-26 092125" src="https://github.com/user-attachments/assets/e42d7860-2a8e-4b40-9b40-13e207f264e8" />

### Bottom Layer

<img width="1000" height="700" alt="Screenshot 2026-12-26 092100" src="https://github.com/user-attachments/assets/4a96c73b-7c6a-4b27-8cbe-257679760afe" />

