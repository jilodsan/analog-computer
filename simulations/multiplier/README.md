# Gilbert-Cell Analog Multiplier

## Overview

This circuit implements analog multiplication using a transistor-based Gilbert-cell configuration.

The multiplier uses 2N3904 NPN bipolar junction transistors to produce an output proportional to the product of two input signals.

## Working Principle

A Gilbert cell uses transistor differential pairs to process two analog input signals.

The circuit generates a differential output current related to the product of the inputs.

This current is converted into an output voltage.

For small input signals, the approximate relationship is:

Vout ≈ K × V1 × V2

Where:

- Vout = Output voltage
- V1 = First input signal
- V2 = Second input signal
- K = Circuit-dependent scaling factor

The scaling factor depends on transistor characteristics, bias currents, and circuit component values.

## Components

- 2N3904 NPN transistors
- Resistors for biasing and output conversion
- Supporting circuit components

## LTspice Simulation

The Gilbert-cell multiplier was designed and simulated using LTspice.

**Simulation File:**

[Multiplier_final (1).asc](Multiplier_final%20%281%29.asc)

## Results

The simulation demonstrates a multiplication-related output response for the applied input signals.

The circuit's behavior depends on transistor matching, bias conditions, and the input signal range.

## My Contribution

I worked on simulating and verifying the Gilbert-cell multiplier using LTspice as part of the Analog Computer project developed by Team Tronic Titans.