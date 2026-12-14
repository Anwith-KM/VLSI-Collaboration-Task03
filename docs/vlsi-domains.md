# VLSI Design Overview & Four Major Domains

**VLSI (Very-Large-Scale Integration)** is the process of integrating millions to billions of transistors onto a single silicon chip (SoC / ASIC). Modern semiconductor workflows split design, verification, and manufacturing handoffs across specialized teams using version control and regression automation.

## 1. Front-End Design (RTL & Synthesis)
- **Focus:** Translating architecture specifications into register-transfer level (RTL) hardware descriptions (Verilog / SystemVerilog) and synthesizing them into a gate-level netlist.
- **Key Activities:** Microarchitecture, RTL coding, lint/CDC checks, logic synthesis, and timing constraint setup (`SDC`).

## 2. Design Verification (DV)
- **Focus:** Proving functional correctness of the design against specifications before taping out.
- **Key Activities:** Testbenches, constrained-random verification, UVM environments, assertions (`SVA`), code/functional coverage, and gate-level simulation.

## 3. Back-End / Physical Design (PD)
- **Focus:** Turning the synthesized gate-level netlist into a physical chip layout (`GDSII`) manufacturable by a foundry.
- **Key Activities:** Floorplanning, power grid design, placement, Clock Tree Synthesis (CTS), routing, Static Timing Analysis (STA), and Physical Verification (DRC / LVS).

## 4. Design for Testability (DFT)
- **Focus:** Adding test structures inside the chip so manufacturing defects can be detected quickly and reliably after fabrication.
- **Key Activities:** Scan insertion, Automatic Test Pattern Generation (ATPG), Built-In Self-Test (BIST), and boundary scan (JTAG).
