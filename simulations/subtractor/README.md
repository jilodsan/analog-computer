# Analog Subtractor Circuit

## Overview

This circuit performs voltage subtraction using a TL084 operational amplifier configured as a differential amplifier.

## Working Principle

The output voltage depends on the difference between two input signals.

For matched resistor ratios:

Vout = (Rf/R1)(V2 - V1)

When Rf = R1:

Vout = V2 - V1

Proper resistor matching is important for accurate subtraction.

## LTspice Simulation

The circuit was simulated using LTspice.

**Simulation File:**

[subtractor.asc](subtractor.asc)

## Results

The simulation demonstrates the difference between the applied input signals.

The simulated output follows the expected subtraction relationship.