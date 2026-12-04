# Design and ASIC Implementation of a Configurable RISC-V-Based Memory Subsystem

A parameterised RV32I memory subsystem (load/store unit, configurable instruction and data caches, store buffer, arbiter and AXI4-Lite master) taken through RTL design, functional verification in Cadence Xcelium and logic synthesis in Cadence Genus. Six cache configurations are compared on area, timing and power, so the silicon cost of each cache design choice is measured instead of being judged on simulation alone.

> Course project: ASIC Design Lab (BEVD301P), School of Electronics Engineering, Vellore Institute of Technology. This repository covers the front-end part of the flow, up to and including logic synthesis.

**Author:** Bapanapalle Pranav
**My contribution:** parameter package and generate structure, cache datapath (tag/data arrays, way comparators, replacement unit), load/store unit, cache controller FSM, store buffer, arbiter, AXI4-Lite master, configuration registers, and the verification environment (unit testbenches, random traffic generator, golden memory, regression across configurations).

---

## Overview

The memory path sits between a minimal multicycle RV32I core and a slow external memory. One RTL description elaborates into several cache organisations through a single header (`mem_cfg.vh`), selected with `+define+CFG_C0` to `CFG_C5`, with no RTL edit needed.

```
rv32i_mem_top (synthesis boundary)
├── rv32i_core            multicycle RV32I integer core
└── mem_subsystem
    ├── lsu               size decode, byte-lane steering, sign/zero extension
    ├── cache (x2)        I-cache and D-cache: tag array, data array, controller, replacement unit
    ├── store_buffer      write FIFO with same-line merging
    ├── bus_arbiter       round-robin between fetch and data
    ├── axi4lite_master   refill and write-back sequencing
    └── cfg_regs          memory-mapped control and hit/miss counters
```

## Configurations

Each configuration changes one variable against the baseline C0.

| Config | Cache size | Ways | Line | Write policy | Varies from baseline |
| --- | --- | --- | --- | --- | --- |
| C0 | 1 KB | 1 | 16 B | write-through | baseline |
| C1 | 1 KB | 2 | 16 B | write-through | associativity |
| C2 | 1 KB | 4 | 16 B | write-through | associativity |
| C3 | 1 KB | 2 | 32 B | write-through | line length |
| C4 | 1 KB | 2 | 16 B | write-back | write policy |
| C5 | 2 KB | 2 | 16 B | write-back | capacity |

## Verification

Three tiers of self-checking testbenches, repeated across configurations:

- **Unit:** LSU, store buffer, tag and data arrays, replacement unit, bus transactions, configuration registers.
- **Cache and subsystem:** `cache_tb` and `mem_subsystem_tb` (random traffic checked against a golden memory) for all six configurations, plus I-cache and LRU variants.
- **Program level:** `soc_tb` runs memcpy, bubble sort, dot product and matrix multiply on the core plus subsystem. All 24 runs (4 programs x 6 configurations) passed.

Full tables: [`results/simulation_results.md`](results/simulation_results.md)

![Regression run](images/simulation/regression_terminal_1.png)

## Synthesis results

Cadence Genus 21.14, slow corner, single 10 ns (100 MHz) clock. All six configurations meet timing with zero violating paths.

| Config | Cell area (um²) | Sequential cells | Worst slack (ps) | Total power (mW) |
| --- | --- | --- | --- | --- |
| C0 | 565,326.3 | 21,050 | 5.5 | 37.038 |
| C1 | 583,752.3 | 21,244 | 10.0 | 37.946 |
| C2 | 590,606.8 | 21,374 | 2.5 | 35.393 |
| C3 | 530,494.6 | 19,677 | 1.9 | 34.619 |
| C4 | 599,780.4 | 21,309 | 15.5 | 38.406 |
| C5 | 1,125,449.7 | 40,638 | 0.3 | 73.236 |

![Area and power by configuration](images/area_power_chart.png)

Full tables: [`results/synthesis_summary.md`](results/synthesis_summary.md) and [`results/synthesis_summary.csv`](results/synthesis_summary.csv)

### Key findings

- **Area is dominated by flip-flops.** No SRAM macros were used, so every cache bit is a flop. Doubling capacity from C4 to C5 raises area by about 88 %.
- **Associativity costs area.** Going from 1 to 2 to 4 ways adds about 3.3 % and 4.5 % area, from extra comparators, the way multiplexer and replacement state.
- **Longer lines save area.** C3 (32 B lines) is the smallest design, about 9 % smaller than C1, because fewer sets need fewer tag and valid bits.
- **Write-back costs logic.** C4 has the most combinational cells of the 1 KB designs because of dirty bits, the write-back path and eviction control.
- **Power follows area.** Register internal power is about 88 % of the total in every configuration.
- **Timing.** All configurations close at 100 MHz. C5 has only 0.3 ps of slack, so 100 MHz is its practical limit with this RTL.
- **Best choice.** C3 has the lowest area and power. C0 was taken forward as the physical-design baseline because it is verified, has positive slack and is among the smallest designs.

Limitations: power values are synthesis estimates with default switching activity. Gate-level simulation and coverage closure are planned for a later stage and are not claimed here.

### Report screenshots

Genus area, power, QoR and timing reports for every configuration are in [`images/synthesis/`](images/synthesis), named by report type and configuration (for example `qor_C3.png`).

| QoR report, C0 | Power report, C5 |
| --- | --- |
| ![QoR C0](images/synthesis/qor/qor_C0.png) | ![Power C5](images/synthesis/power/power_C5.png) |

## Repository structure

```
RISCV-Memory-Subsystem-ASIC/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── Assignment_IX_Front_End_Report.docx / .pdf
├── images/
│   ├── area_power_chart.png
│   ├── rtl/              RTL top and core in the editor
│   ├── simulation/       regression terminal screenshots
│   └── synthesis/
│       ├── area/  power/  qor/  timing/    one screenshot per configuration (C0-C5)
└── results/
    ├── synthesis_summary.md / .csv
    └── simulation_results.md
```

This repository holds the report, results tables and report screenshots. The RTL sources, testbenches and Genus scripts are not part of this upload.

## Tools

Cadence Xcelium (simulation), Cadence Genus 21.14 (logic synthesis).

## Next steps

Back-end flow (floorplan, placement, clock-tree synthesis, routing, signoff), gate-level simulation of the netlist, SAIF-based power analysis and coverage closure.

## License

Released under the [MIT License](LICENSE).
