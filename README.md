#RISC-CPU-16-BIT

## Overview
A high-performance 16-bit RISC processor core designed using **Verilog HDL**, based on the MIPS architecture. This project focuses on efficient instruction execution through a multi-stage pipeline and robust hazard handling.

## Key Features
- **5-Stage Pipeline**: Implemented IF (Instruction Fetch), ID (Decode), EX (Execute), MEM (Memory), and WB (Write Back) stages to maximize throughput.
- **Instruction Set**: Supports core R-type, I-type, and J-type instructions including arithmetic, logic, data transfer, and control flow.
- **Hazard Handling**: Integrated logic to detect and resolve data and control hazards within the pipeline.
- **Architectural Components**: Includes a custom ALU, 8x16-bit Register File, and a centralized Control Unit.

## Tools & Environment
- **Board**: Arty Z7-20 (XC7Z020-1CLG400C)
- **Language**: Verilog HDL
- **Tool**: Xilinx Vivado (Synthesis & Simulation)
