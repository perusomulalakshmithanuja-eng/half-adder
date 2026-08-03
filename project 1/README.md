# Half Adder using Verilog

## Overview

A Half Adder is a combinational circuit that adds two single-bit binary inputs.

Inputs:
- A
- B

Outputs:
- Sum
- Carry

## Logic Equations

Sum = A XOR B

Carry = A AND B

## Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
|0|0|0|0|
|0|1|1|0|
|1|0|1|0|
|1|1|0|1|

## Files

- half_adder.v : Verilog design
- half_adder_tb.v : Testbench
- simulation_results.png : Simulation waveform

## Software Used

- ModelSim
- Vivado
- Icarus Verilog
- GTKWave

## How to Run

Compile:

iverilog -o half_adder half_adder.v half_adder_tb.v

Run:

vvp half_adder

View waveform:

gtkwave half_adder.vcd