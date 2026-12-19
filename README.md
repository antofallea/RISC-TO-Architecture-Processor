# RISC-TO Architecture Processor

<p align="left">
  <a href="https://github.com/antofallea/RISC-TO-Architecture-Processor/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/antofallea/RISC-TO-Architecture-Processor/ci.yml?style=for-the-badge&label=Verilog_CI&logo=githubactions" alt="Verilog CI" />
  </a>
  <img src="https://img.shields.io/badge/HDL-Verilog-00a82d?style=for-the-badge" alt="Verilog HDL" />
  <a href="https://github.com/antofallea/RISC-TO-Architecture-Processor/releases">
    <img src="https://img.shields.io/github/v/release/antofallea/RISC-TO-Architecture-Processor?style=for-the-badge&color=0ea5e9" alt="Release" />
  </a>
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
</p>

A custom-designed Reduced Instruction Set Computer (RISC) processor architecture. This repository contains the hardware description and implementation details of a lightweight, efficient, and modular RISC CPU. The project explores core computer architecture concepts, from instruction decoding to the execution datapath.

📌 Project Overview
The RISC-TO processor is built from the ground up to demonstrate how hardware executes software. By utilizing a Reduced Instruction Set, the architecture focuses on executing a small, highly optimized set of instructions. The design includes all fundamental CPU components, including the Arithmetic Logic Unit (ALU), Control Unit, Register File, and Memory interfaces.

Whether implemented as a single-cycle datapath or a pipelined architecture, this project serves as a practical exploration of digital logic design and computer organization.

🚀 Key Features
Custom Instruction Set Architecture (ISA): A streamlined set of instructions for arithmetic, logical, memory access, and branching operations.

Arithmetic Logic Unit (ALU): The computational heart of the processor, handling mathematical and bitwise operations.

Control Unit: Decodes instructions and generates the precise control signals required to route data through the CPU multiplexers, registers, and ALU.

Register File: A fast-access storage array for temporary variables and operand data during execution.

Modular Datapath: Designed with clean abstraction, allowing individual components (Fetch, Decode, Execute, Memory, Write-back) to be tested and upgraded independently.

🛠️ Tech Stack & Tools
To simulate and synthesize this processor, you will typically need Hardware Description Language (HDL) simulation tools.

Language: VHDL or Verilog (Check source files for specific implementation)

Simulation Tools:

ModelSim / Questa

GHDL (Open-source VHDL simulator)

Xilinx Vivado or Intel Quartus (for FPGA synthesis)

Run the simulation to generate the waveforms.

Observe the clock cycles, program counter (PC) progression, and register state changes to verify that instructions are being executed correctly.

👨‍💻 Author
Antonio Fallea

GitHub: @antofallea
