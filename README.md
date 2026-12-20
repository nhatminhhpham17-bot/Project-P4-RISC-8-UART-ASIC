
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
├── reports/       # Synthesis, pre-layout STA, jitter STA, formal LEC, and signoff summary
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
- **Final GDSII:** `results/risc8_uart_top.gds` (copied from `runs/RUN_2026-11-19_12-52-59/final/gds/risc8_uart_top.gds`)
- **Pre-Layout Reports (`reports/`):** Yosys synthesis (`synth_stat.txt`, `synth_check.txt`), OpenSTA (`sta_presynth.rpt`, `sta_jitter.rpt`), and formal equivalence (`lec_status.txt`).
