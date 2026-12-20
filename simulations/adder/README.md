# Analog Adder Circuit

## Overview

This circuit implements voltage addition using TL084 operational amplifiers.

An inverting summing amplifier combines two input signals, followed by an inverting stage to produce a positive sum.

## Working Principle

For appropriately selected resistor values, the ideal output is:

Vout = V1 + V2

The first operational amplifier generates the negative sum of the input voltages.

The second amplifier inverts this result to obtain the positive sum.

## LTspice Simulation

The circuit was simulated in LTspice to examine its input-output relationship.

**Simulation File:**

[adder_simulation.asc](adder_simulation.asc)

## Results

The simulated output follows the sum of the two sinusoidal input signals.

The simulation demonstrates the expected behavior of the op-amp-based adder.