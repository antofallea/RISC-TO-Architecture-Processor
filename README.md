# RISC-TO Architecture Processor

<p align="left">
  <a href="https://github.com/antofallea/RISC-TO-Architecture-Processor/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/antofallea/RISC-TO-Architecture-Processor/ci.yml?style=for-the-badge&label=Verilog_CI&logo=githubactions" alt="Verilog CI" />
  </a>
  <img src="https://img.shields.io/badge/CircuitVerse-Verilog_Netlist-00a82d?style=for-the-badge" alt="CircuitVerse Verilog Netlist" />
  <a href="https://github.com/antofallea/RISC-TO-Architecture-Processor/releases">
    <img src="https://img.shields.io/github/v/release/antofallea/RISC-TO-Architecture-Processor?style=for-the-badge&color=0ea5e9" alt="Release" />
  </a>
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
</p>

Modular 8-bit **RISC-TO** processor designed for the **Computer Architecture (*Architettura degli Elaboratori*)** course at the University of Turin (UniTO).

The circuit was built from gate-level primitives in **CircuitVerse** (from half/full adders and SR/D latches up to the full CPU datapath), exported as a structural **Verilog netlist** (`ArchElab_RISC-TO.v`), patched to fix exporter syntax artifacts, and continuously verified for syntax and elaboration correctness using **Icarus Verilog** (`iverilog -g2012 -Wall`) in GitHub Actions CI.

## Architecture & Modules in `ArchElab_RISC-TO.v`

| Subsystem | Verilog Modules | Role |
| :--- | :--- | :--- |
| **Arithmetic & Logic** | `half_adder`, `full_adder`, `ALU_1bit_v0`, `ALU_1bit_v1`, `ALU_1bit_v2`, `ALU_4bit`, `ALU_8bit` | Ripple-carry arithmetic, bitwise logic, zero/overflow detection, and 8-bit datapath execution |
| **Sequential Storage** | `latch_SR`, `latch_D`, `flipflop_D_rising`, `flipflop_D_falling`, `\8bit-register`, `\8x8_register_file` | Edge-triggered state elements and dual-read, single-write 8×8-bit register file |
| **Instruction Decode & Control** | `\r-type`, `load`, `store`, `branch`, `control_unit`, `ALU_control`, `imm_gen` | Opcode decoding, datapath control signal generation (`Branch`, `ALUOp`, `ALUSrc`, `MemtoReg`, `RegWrite`, `MemRead`, `MemWrite`), and immediate generation |
| **Memory & Top-Level** | `instruction_memory`, `\RISC-TO` | Instruction fetch path and top-level processor integration (`clk_0`, `reset`, `power`) |

## Verification (Icarus Verilog)

```bash
sudo apt-get install -y iverilog
iverilog -g2012 -Wall -o /tmp/risc_to.vvp ArchElab_RISC-TO.v
```

> **Note on provenance:** `ArchElab_RISC-TO.v` is a structural Verilog netlist exported from a gate-level CircuitVerse schematic (not hand-written behavioral RTL), with a post-export syntax fix applied so it elaborates cleanly under Icarus Verilog (`iverilog -g2012 -Wall`).

## Author

**Antonio Fallea** — [@antofallea](https://github.com/antofallea)
