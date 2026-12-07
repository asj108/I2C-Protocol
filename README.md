# I2C Master-Slave Protocol Implementation

[![Simulation](https://github.com/asj108/I2C-Protocol/actions/workflows/simulate.yml/badge.svg)](https://github.com/asj108/I2C-Protocol/actions/workflows/simulate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

This repository contains a complete, synthesizable I2C master and slave implementation written in Verilog, along with a top-level wrapper and a comprehensive self-checking testbench.

## Features
- **Parameterized Clocks:** Configurable system clock and I2C bus frequencies via module parameters.
- **Addressing Modes:** Fully supports both standard 7-bit and extended 10-bit addressing.
- **Advanced Protocol Handling:** Natively implements intentional clock stretching and repeated-START conditions for seamless multi-message transfers.
- **Burst Operations:** Supports multi-byte burst reads and writes (e.g., configuring multiple consecutive registers).
- **Self-Checking Verification:** Includes a testbench that validates protocol edge cases, including NACK recovery and clock stretch handshakes, outputting a clear pass/fail summary.

## File Structure
```
.
├── rtl/
│   ├── i2c_system_top.v    # Top-level wrapper: instantiates master + slave, SDA/SCL pull-ups
│   ├── i2c_master.v        # I2C master state machine: transmit, receive, bus clock generation
│   └── i2c_slave.v         # I2C slave with a 16-byte internal register memory
├── tb/
│   └── tb_i2c_protocol.v   # Self-checking simulation testbench (8 tests)
├── .github/workflows/
│   └── simulate.yml        # Runs the testbench automatically on every push and pull request
├── LICENSE
└── README.md
```

## Hardware & Toolchain
- **Language:** Verilog HDL
- **Simulation & Synthesis:** Xilinx Vivado (simulation also runs on the free Icarus Verilog)
- **Target Hardware:** Designed for compatibility with FPGAs such as the Nexys 4 DDR (Artix-7), but easily portable to other architectures.

## Quick Simulation (Icarus Verilog)
```sh
iverilog -g2012 -o sim.vvp rtl/*.v tb/tb_i2c_protocol.v
vvp sim.vvp
```
The testbench prints a `TEST SUMMARY` with pass/fail counts and writes `i2c_protocol_sim.vcd`, which you can open in GTKWave. The same simulation runs on GitHub Actions for every push and pull request (see the badge above).

## Usage in Xilinx Vivado

### 1. Project Setup
1. Open Xilinx Vivado and create a new **RTL Project**.
2. When prompted for parts/boards, select your target FPGA (e.g., Nexys 4 DDR).
3. In the **Add Sources** menu, click **Add Files** and import:
   - `rtl/i2c_system_top.v`
   - `rtl/i2c_master.v`
   - `rtl/i2c_slave.v`
4. Vivado will automatically set `i2c_system_top.v` as the top module.

### 2. Simulation
1. In the **Sources** pane, add `tb/tb_i2c_protocol.v` under **Simulation Sources**.
2. Click **Run Simulation** -> **Run Behavioral Simulation** in the Flow Navigator.
3. Check the **Tcl Console** for the automated testbench output (Pass/Fail counts). You can also view the I2C transactions directly in the waveform viewer.

### 3. Synthesis & Implementation
1. Click **Run Synthesis** to compile the RTL into hardware primitives.
2. To run this on physical hardware, you will need to create and add an **XDC Constraints File** mapping the `clk`, `sda`, and `scl` ports to your specific FPGA pins.

> Tip: create the Vivado project **outside** this folder (or let `.gitignore` handle it) so generated files such as `.Xil/`, `*.runs/` and logs never get committed.

## License
Released under the [MIT License](LICENSE).
