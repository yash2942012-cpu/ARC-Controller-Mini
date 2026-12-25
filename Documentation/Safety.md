# Safety and Bring-Up Notes

## Battery

- Designed for a 2S lithium battery pack.
- A fully charged conventional 2S lithium-ion pack can reach 8.4 V; verify the exact cell chemistry and charger requirements.
- The board does **not** charge the battery.
- Charge the pack using an appropriate external 2S balance charger with individual-cell monitoring and protection.
- Confirm connector polarity and cell-midpoint wiring before connecting a pack.
- The BQ76907 undervoltage design target is 2.8 V per cell; verify configuration and protection behaviour on the assembled board.

## Current rating

The project has a 20 A continuous battery-current design target.

Before attempting high-current operation, validate:
- Battery connector and cable ratings
- Fuse rating, time-current curve, interrupt rating, and thermal derating
- Reverse-protection MOSFET conduction and gate stress
- Current-sense shunt power rating and PCB thermal performance
- BQ protection MOSFET resistance, gate drive, and transient VGS limits
- Copper width/area, finished copper thickness, via arrays, and temperature rise
- PCB temperature under worst-case sustained load

## External motor supply

The motor drivers have a separate external motor-power input. The current design intentionally does not include additional reverse-polarity or overvoltage protection at this input.

- Use a regulated DC supply within the documented 2.7–10.8 V operating target.
- Observe the connector polarity exactly.
- Never exceed the driver or board limits.
- Check motor stall current and driver temperature.
- Disconnect power before changing motor wiring.

## Logic and GPIO

- ESP32-S3 GPIO is not 5 V tolerant.
- Use 3.3 V-compatible encoder and expansion signals.
- Confirm the final module pinout and reserved pins before connecting external hardware.

## Ground domains and test equipment

BAT_GND and SYS_GND are intentionally distinct. Do not connect them together through test equipment, USB peripherals, grounded oscilloscope clips, external modules, or accidental copper pours. Use appropriately isolated or differential measurement methods when probing across the domains.

