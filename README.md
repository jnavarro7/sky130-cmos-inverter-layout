# sky130-cmos-inverter-layout

Layout of a CMOS inverter created in Magic VLSI with the SkyWater 130 nm open-source PDK.

## Overview

This repository contains a complete layout implementation of a CMOS inverter using the SkyWater 130 nm (SW130) process kit, designed in Magic EDA and exported to GDSII formats.

**Tech Stack:** SkyWater 130 nm + Magic VLSI + Verilog-Syn → Verilog-DL → LEF

## Directory Structure

```
sky130-cmos-inverter-layout/
├── docs/         # Documentation and diagrams (inverter.png)
├── layout/       # Layout database files (.def) and GDSII exports
├── netlist/      # Input netlist files (Verilog, LEF)
```

## Design Details

### CMOS Inverter Specifications

- **Technology Node:** SkyWater 130 nm  
- **Width Ratio (PMOS/NMOS):** 2.5:1 (standard scaling)  
- **W/L (NMOS):** Typically 4/40 nm  
- **W/L (PMOS):** Typically 10/40 nm  

### Function

```
    VDD ----+---- Output
            |
            +--- PMOS (P-type transistor)
            |
    Input --+------ NMOS (N-type transistor)
            |
    GND ----+------- Ground
```

## Tooling

- **Design:** Magic EDA (`write_db` command)
- **Language:** Verilog-A15 → Verilog-DFL → LEF
- **Export:** `magic -ofst <file> -s <format>` for GDSII/GDSIII

## Usage

```bash
# View schematic visualization
open docs/inverter.png

# Check layout files
ls -la layout/*.def

# Export GDSII
magic -sp input.lef -ofst output.gds
```

## License

MIT License — Open source hardware, educational use welcome.  
© 2024 SkyWater PDK contributors