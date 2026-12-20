# Project P4 — RISC-8 UART ASIC (RTL-to-GDSII on Sky130)

**Author:** Pham Xuan Nhat Minh (`HE200288`)  
**Program:** FPT University — HCL GUVI Semiconductor & VLSI OJT Program  
**PDK:** SkyWater Sky130 (`sky130_fd_sc_hd`, 130 nm)  
**Top Module:** `risc8_uart_top`  
**Signoff Run:** `RUN_2026-11-19_12-52-59` — **P4 SIGNOFF: ALL TARGETS MET**

## Architecture & RTL Modules (`src/`)

- `risc8_uart_top.v` — Top-level integration of the 8-bit RISC processor and UART transceiver.
- `risc8_core.v` — 8-bit RISC CPU control and datapath core.
- `alu.v` — Arithmetic Logic Unit.
- `regfile.v` — General-purpose register file.
- `prog_rom.v` — On-chip instruction ROM.
- `data_ram.v` — On-chip data RAM.
- `uart_tx.v` / `uart_rx.v` — Serial UART transmitter and receiver modules.

## Repository Structure

```text
.
├── src/           # Synthesizable Verilog RTL (8 modules)
├── tb/            # Testbenches for RTL and gate-level verification
├── scripts/       # Assembler (asm8.cpp), signoff summary (signoff_summary.cpp), flow scripts
├── reports/       # Synthesis, pre-layout STA, jitter STA, formal LEC, signoff summary & final metrics
├── results/       # Synthesized netlist (risc8_uart_top.synth.v) & final GDSII (risc8_uart_top.gds)
├── sim/           # Simulation artifacts (gate-level netlist & waveform)
├── slide_images/  # Block schematics and layout renders
└── README.md
```

## Verification & Physical Signoff Summary (`tt` Corners)

| Signoff Metric | Result | Target | Status |
| :--- | :--- | :--- | :--- |
| Setup Worst Slack (WNS) | `+0.852 ns` | `>= 0 ns` | PASS |
| Setup TNS | `0.000 ns` | `= 0 ns` | PASS |
| Hold Worst Slack (WNS) | `+0.308 ns` | `>= 0 ns` | PASS |
| Hold TNS | `0.000 ns` | `= 0 ns` | PASS |
| Real Clock Skew | `0.032 ns` | `<= 0.100 ns` | PASS |
| Routing / Magic / KLayout DRC | `0 / 0 / 0` | `0` | PASS |
| LVS Errors | `0` | `0` | PASS |
| Antenna Violating Nets | `0` | `0` | PASS |

*Note (`ss` corner reference): Setup WNS = `-2.758 ns`, Hold WNS = `+0.345 ns`.*

## Physical Implementation Metrics

- **Standard Cell Instances:** `3,520`
- **Core Area:** `27,705.3 µm²`
- **Core Utilization:** `86.41%` (`0.864065`)
- **Die Dimensions:** `178.46 µm × 189.18 µm`
- **Final GDSII:** `results/risc8_uart_top.gds` (`4.3 MB`, extracted from `runs/RUN_2026-11-19_12-52-59/final/gds/risc8_uart_top.gds`)
- **Pre-Layout Reports (`reports/`):** Yosys synthesis (`synth_stat.txt`, `synth_check.txt`), OpenSTA (`sta_presynth.rpt`, `sta_jitter.rpt`), and formal equivalence (`lec_status.txt`).

## Note on Repository Size & Excluded Intermediate Run Files

- **Original Local Size:** The complete local project directory was **308 MB**.
- **Root Cause:** Roughly **96%** of that footprint (**297 MB**) came from the auto-generated `runs/RUN_2026-11-19_12-52-59/` directory, which stores 70+ intermediate physical-design stage snapshots (temporary OpenROAD databases, verbose per-stage STA/PnR logs, intermediate DEF/ODB/SPICE files, and duplicate Magic/KLayout streamouts).
- **Why `runs/` Was Excluded:** Keeping hundreds of megabytes of transient build artifacts exceeds GitHub manual upload limits and bloats Git history. Compiled host executables (`*.out`, `scripts/asm8`, `scripts/signoff_summary`), Windows metadata (`*:Zone.Identifier`), and the duplicate reference GDSII were also omitted.
- **Impact Assessment (No Impact):** Excluding `runs/` has **zero impact** on design completeness, verification, or reproducibility:
  1. All design sources, testbenches, C++ tool sources, and flow scripts are fully retained, so the entire `runs/` directory can be deterministically regenerated at any time.
  2. All final signoff deliverables from `RUN_2026-11-19_12-52-59` are preserved directly in this repository: the final GDSII (`results/risc8_uart_top.gds`), synthesized netlist (`results/risc8_uart_top.synth.v`), signoff summary (`reports/signoff_summary.txt`), final JSON metrics (`reports/final_metrics.json`), and pre-layout synthesis/STA/LEC reports.
