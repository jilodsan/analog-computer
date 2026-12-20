# Analog Computer

**EN2091 – Laboratory Practice and Projects**  
**Department of Electronic and Telecommunication Engineering**  
**University of Moratuwa, Sri Lanka**

**Team:** Tronic Titans | Group 25

## Project Overview

This project presents a hardware-based analog computer developed to perform mathematical operations using continuous electrical signals.

Unlike digital computers, which process discrete binary values, analog computers represent quantities using continuously varying signals such as voltages.

Our system implements five mathematical operations using operational amplifiers and a transistor-based Gilbert-cell multiplier.

The project involved circuit design, LTspice simulation, PCB development, hardware implementation, testing, and enclosure design.

### Final Prototype

![Completed Analog Computer](images/final_product.jpeg)

*Completed Analog Computer developed by Team Tronic Titans.*

## Mathematical Operations

| Operation | Circuit Implementation | Ideal Relationship |
|---|---|---|
| Addition | Op-amp summing amplifier | Vout = V1 + V2 |
| Subtraction | Op-amp differential amplifier | Vout = V2 - V1 |
| Multiplication | BJT-based Gilbert cell | Vout ≈ K(V1 × V2) |
| Differentiation | Op-amp differentiator | Vout = -RC(dVin/dt) |
| Integration | Op-amp integrator | Vout = -(1/RC)∫Vin dt + Vout(0) |

The output relationships assume appropriate circuit configurations, component values, and operating conditions.

## Hardware Components

| Component | Purpose |
|---|---|
| TL084CN Operational Amplifier | Addition, subtraction, differentiation, integration, and signal conditioning |
| 2N3904 NPN Transistors | Gilbert-cell analog multiplication |
| Resistors | Gain adjustment and transistor biasing |
| Capacitors | Integration, differentiation, and filtering |
| Custom PCB | Integration of the analog computing circuits |
| Connectors and Controls | Input/output selection and circuit adjustment |

### Circuit Schematics

The complete circuit design integrates the mathematical operation blocks, signal selection, and supporting circuitry.

**Schematic View 1**

![Analog Computer Circuit Schematic 1](images/schematic_view_1.png)

**Schematic View 2**

![Analog Computer Circuit Schematic 2](images/schematic_view_2.png)

## Tools and Technologies

- **LTspice** – Circuit simulation and waveform analysis
- **SolidWorks** – Mechanical enclosure design
- **PCB Design Tools** – Schematic capture and PCB layout
- **Electronic Test Equipment** – Hardware testing and signal verification

## Circuit Simulations

The five mathematical operations were simulated using LTspice to examine their expected input-output relationships.

The following simulation source files are currently available in this repository:

| Circuit | Description | Files |
|---|---|---|
| Adder | Op-amp-based addition | [View](simulations/adder/) |
| Subtractor | Differential amplifier | [View](simulations/subtractor/) |
| Multiplier | BJT-based Gilbert-cell multiplier | [View](simulations/multiplier/) |

### Gilbert-Cell Multiplier

The transistor-based Gilbert-cell circuit implements analog multiplication.

![Gilbert-Cell Multiplier Schematic](images/gilbert_cell_schematic.png)

The multiplier produces an output approximately proportional to the product of two input signals within its intended operating range.

[View LTspice Multiplier Simulation](simulations/multiplier/)

The differentiator and integrator were also simulated and tested as part of the completed project. Their source files can be added to this repository later.

## PCB Design

The individual mathematical operation circuits were integrated into a custom PCB design.

The PCB includes:

- Analog computing circuit blocks
- Input and output connections
- Power supply connections
- Gain and signal-selection circuitry
- Supporting passive components

### PCB Layout

![Analog Computer PCB Layout](images/pcb_layout.png)

### PCB 3D View

![Analog Computer PCB 3D Model](images/pcb_3d_view.png)

The completed PCB was assembled and tested as part of the final hardware implementation.

Additional PCB design files and images will be added to the [PCB and Schematic](PCB%20and%20Schematic/) directory.

## Enclosure Design

A protective enclosure was designed using SolidWorks to accommodate the assembled PCB and electronic components.

The enclosure provides:

- Space for the PCB and internal wiring
- Access to external connectors and controls
- Ventilation openings
- Mechanical protection for the circuit

The final assembled analog computer was installed inside the designed enclosure.

Additional design files and photographs will be added to the [Enclosure](Enclosure/) directory.

## Testing and Results

All five mathematical operations were evaluated through LTspice simulations and practical hardware testing.

The completed PCB produced output signals corresponding to:

- Addition and subtraction of input voltages
- Gilbert-cell multiplication
- Differentiation of time-varying signals
- Integration of input waveforms

The hardware demonstrated the basic functionality of all five operations.

Practical results showed deviations from ideal circuit behavior due to component tolerances, transistor mismatch, operational amplifier limitations, and electrical noise.

## My Contributions

My primary responsibilities included:

- Simulating and verifying the BJT-based Gilbert-cell multiplier using LTspice.
- Contributing to the PCB schematic design and completing PCB layout work.
- Participating in PCB assembly, hardware implementation, testing, and debugging.

This project strengthened my experience in analog circuit simulation, PCB design, electronics hardware development, and collaborative engineering.

## Project Team

**Tronic Titans – University of Moratuwa**

- Jilodsan Rajgiry
- Thilishaan Muthukumar
- Thushanthan P.
- Vanujan Pilendrakumar

### Team Tronic Titans

![Team Tronic Titans](images/team_members.jpg)

This project was completed collaboratively as part of the EN2091 Laboratory Practice and Projects module.

## Repository Structure

```text
analog-computer/
├── README.md
├── .gitignore
├── simulations/
│   ├── adder/
│   ├── subtractor/
│   └── multiplier/
├── PCB and Schematic/
├── Enclosure/
└── docs/
```

## Future Improvements

Possible improvements include:

- Improving multiplier accuracy through better transistor matching
- Reducing integrator offset and drift
- Improving gain calibration
- Minimizing noise and signal distortion
- Expanding project documentation and simulation results

## Documentation

Additional technical documentation and project files will be organized in the [docs](docs/) directory.

---

**Developed by Team Tronic Titans | University of Moratuwa**