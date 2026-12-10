# Ibex RISC-V Core — RTL-to-GDSII Physical Design using OpenROAD

An RTL-to-GDSII physical design implementation of the **Ibex 32-bit RISC-V processor core** using OpenROAD Flow Scripts (ORFS), targeting the SkyWater SKY130HD standard-cell library.

This project demonstrates the digital ASIC physical design flow, starting from RTL synthesis and progressing through floorplanning, power distribution network generation, placement, clock tree synthesis, routing, and final GDSII generation.

**Project Focus:** ASIC Physical Design | RTL-to-GDSII | OpenROAD | SKY130HD

---

## Project Overview

| Parameter | Details |
|---|---|
| Design | Ibex RISC-V Processor Core |
| Architecture | 32-bit RISC-V |
| RTL Language | SystemVerilog |
| Technology | SkyWater SKY130HD |
| Physical Design Flow | OpenROAD Flow Scripts (ORFS) |
| Synthesis Tool | Yosys |
| HDL Frontend | Slang |
| Physical Design Tool | OpenROAD |
| Layout Viewer | KLayout |
| Target Clock Period | 8 ns |
| Target Frequency | 125 MHz |

---

## Physical Design Flow

The Ibex processor was implemented through the following stages:

1. RTL synthesis using Yosys and Slang
2. Floorplanning and core area definition
3. Power Distribution Network (PDN) generation
4. Global placement
5. Detailed placement
6. Clock Tree Synthesis (CTS)
7. Global routing
8. Detailed routing
9. Final layout generation and GDSII export

---

## Physical Design Implementation

### 1. Floorplanning

![Ibex Floorplan](ibex_screenshots/ibex_floorplan.png)

### 2. Global Placement

![Ibex Global Placement](ibex_screenshots/ibex_3_3_placement.png)

### 3. Detailed Placement

![Ibex Detailed Placement](ibex_screenshots/ibex_3_5_placement.png)

### 4. Clock Tree Synthesis

![Ibex Clock Tree Synthesis](ibex_screenshots/ibex_cts.png)

### 5. Global Routing

![Ibex Global Routing](ibex_screenshots/ibex_5_1_grt.png)

### 6. Final Layout

![Ibex Final Layout](ibex_screenshots/ibex_final.png)

---

## Design Configuration

The physical design was configured using the ORFS design configuration files.

| Parameter | Configuration |
|---|---|
| Platform | SKY130HD |
| Core Utilization | 50% |
| Target Clock Period | 8 ns |
| Placement Density Lower-Bound Addon | 0.25 |
| CTS Cluster Size | 20 |
| CTS Cluster Diameter | 50 |
| Hierarchical Flow | Enabled |

Additional configuration files, including timing constraints and FastRoute settings, are available in `designs/sky130hd/ibex/`.

---

## Implementation Results

The final physical design outputs and implementation reports are included in this repository.

| Metric | Result |
|---|---|
| Target Clock Period | 8 ns |
| Target Frequency | 125 MHz |
| Final Worst Slack | -0.38 ns |

**Timing Analysis:** The reported final worst slack is negative (-0.38 ns), indicating that the implementation does not meet the specified timing target.

Detailed timing, placement, routing, synthesis, and physical design information is available in the `reports/` directory.

---

## Final Design Outputs

The following implementation files were generated:

| File | Description |
|---|---|
| `6_final.gds` | Final GDSII layout |
| `6_final.def` | Final physical design database export |
| `6_final.spef` | Standard Parasitic Exchange Format |
| `6_final.v` | Final implementation Verilog netlist |
| `6_final.sdc` | Final timing constraints |
| `1_2_yosys.v` | Synthesized Verilog netlist |

All selected outputs are available under:

`results/sky130hd/ibex/base/`

---

## Repository Structure

```text
ibex-rtl-to-gds-openroad/
│
├── designs/
│   ├── sky130hd/
│   │   └── ibex/
│   │       ├── config.mk
│   │       ├── constraint.sdc
│   │       ├── constraint_doe.sdc
│   │       ├── fastroute.tcl
│   │       └── autotuner.json
│   │
│   └── src/
│       └── ibex_sv/
│           ├── RTL source files
│           ├── syn/
│           └── vendor/
│
├── reports/
│   └── sky130hd/ibex/base/
│
├── results/
│   └── sky130hd/ibex/base/
│       ├── 6_final.gds
│       ├── 6_final.def
│       ├── 6_final.spef
│       ├── 6_final.v
│       ├── 6_final.sdc
│       └── 1_2_yosys.v
│
├── screenshots/
│   ├── ibex_floorplan.png
│   ├── ibex_3_3_placement.png
│   ├── ibex_3_5_placement.png
│   ├── ibex_cts.png
│   ├── ibex_5_1_grt.png
│   └── ibex_final.png
│
├── docs/
├── .gitignore
└── README.md
```

---

## Tools and Technologies

- **SystemVerilog** — RTL design representation
- **Yosys** — Logic synthesis
- **Slang** — SystemVerilog frontend
- **OpenROAD** — Automated physical design
- **OpenROAD Flow Scripts (ORFS)** — RTL-to-GDS implementation flow
- **SkyWater SKY130HD** — Open-source standard-cell technology
- **KLayout** — GDSII layout inspection
- **Docker** — Tool environment
- **Ubuntu on WSL** — Development environment

---

## Reproducing the Implementation

This project uses the OpenROAD Flow Scripts framework.

To reproduce the implementation:

1. Set up OpenROAD Flow Scripts and the SKY130HD platform.
2. Place the Ibex RTL source files under `flow/designs/src/ibex_sv/`.
3. Place the design configuration under `flow/designs/sky130hd/ibex/`.
4. Navigate to the ORFS `flow/` directory.
5. Execute:

```bash
make DESIGN_CONFIG=./designs/sky130hd/ibex/config.mk
```

The design configuration, selected implementation outputs, and reports are provided for reference. A compatible ORFS environment and SKY130HD platform are required to reproduce the flow.

---

## Acknowledgements and Licensing

The processor RTL used in this project is based on the open-source **Ibex RISC-V core**, developed by lowRISC.

The original RTL license and relevant source files are retained in this repository. Please refer to the upstream project for its licensing terms and documentation.

- [Ibex RISC-V Core — lowRISC](https://github.com/lowRISC/ibex)
- [OpenROAD Flow Scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)
- [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk)

---

**Project Domain:** VLSI Design | ASIC Physical Design | RTL-to-GDSII Implementation
