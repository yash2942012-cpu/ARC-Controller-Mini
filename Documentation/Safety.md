# Safety and Bring-Up Notes

> **Prototype warning:** ARC-Controller-Mini is a work-in-progress design. It has not yet been qualified for production or validated for its target current. Incorrect battery wiring or unverified protection circuitry can cause component damage, fire, or injury.

## Battery

- Designed for a 2S lithium battery pack.
- A fully charged conventional 2S lithium-ion pack can reach 8.4 V; verify the exact cell chemistry and charger requirements.
- The board does **not** charge the battery.
- Charge the pack using an appropriate external 2S balance charger with individual-cell monitoring and protection.
- Confirm connector polarity and cell-midpoint wiring before connecting a pack.
- The BQ76907 undervoltage design target is 2.8 V per cell; verify configuration and protection behaviour on the assembled board.

## Current rating

The project has a 20 A continuous battery-current design target. This is **not a verified board rating**.

Before attempting high-current operation, validate:
- Battery connector and cable ratings
- Fuse rating, time-current curve, interrupt rating, and thermal derating
- Reverse-protection MOSFET conduction and gate stress
- Current-sense shunt power rating and PCB thermal performance
- BQ protection MOSFET resistance, gate drive, and transient VGS limits
- Copper width/area, finished copper thickness, via arrays, and temperature rise
- PCB temperature under worst-case sustained load

Do not infer a 20 A rating from 2 oz copper or a copper pour alone.

## External motor supply

The motor drivers have a separate external motor-power input. The current design intentionally does not include additional reverse-polarity or overvoltage protection at this input.

- Use a regulated DC supply within the documented 2.7–10.8 V operating target.
- Observe the connector polarity exactly.
- Never exceed the driver or board limits.
- Check motor stall current and driver temperature.
- Disconnect power before changing motor wiring.

## Servo supply

Do not assume the servo rail can supply the stall current of two servos simultaneously. Validate the regulator, inductor, capacitors, copper, connectors, and wiring under the expected peak load.

## Logic and GPIO

- ESP32-S3 GPIO is not 5 V tolerant.
- Use 3.3 V-compatible encoder and expansion signals.
- Confirm the final module pinout and reserved pins before connecting external hardware.

## Ground domains and test equipment

BAT_GND and SYS_GND are intentionally distinct. Do not connect them together through test equipment, USB peripherals, grounded oscilloscope clips, external modules, or accidental copper pours. Use appropriately isolated or differential measurement methods when probing across the domains.

## First power-up checklist

1. Inspect the assembled PCB for solder bridges, polarity errors, and misplaced components.
2. Check resistance between each supply rail and its return before applying power.
3. Verify BAT_GND/SYS_GND isolation as designed.
4. Power the logic section from a current-limited supply first.
5. Verify regulator outputs and USB power-path behaviour.
6. Test battery protection using a controlled setup and current-limited equipment.
7. Test the motor drivers without motors, then with a suitable low-risk load.
8. Monitor component and PCB temperatures throughout testing.

Do not connect a high-energy battery pack until the protection and power paths have been reviewed and tested.
