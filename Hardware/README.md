# Hardware Files

This directory is reserved for the design source and release artifacts.

## Planned contents

```text
Hardware/
├── Schematic/
│   └── (EasyEDA schematic source and PDF exports)
├── PCB/
│   └── (EasyEDA PCB source and fabrication layout exports)
├── BOM/
│   └── (Bill of materials with manufacturer part numbers)
└── Manufacturing/
    └── (Gerbers, drill files, and fabrication notes)
```

These folders will be populated when the corresponding source/export files are supplied and reviewed. No manufacturing-ready files are currently included.

## Before a hardware release

- Verify schematic ERC and PCB DRC.
- Reconcile the BOM against the final schematic and footprints.
- Verify all connector pinouts and polarity markings.
- Confirm manufacturer stackup and finished copper thickness.
- Validate current paths and thermal performance.
- Review battery protection, MOSFET gate stress, and shunt ratings.
- Inspect Gerbers and drill files in an independent viewer.
- Record the tested PCB revision and fabrication parameters.
