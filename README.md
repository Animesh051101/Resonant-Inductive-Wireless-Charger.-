# Resonant Inductive Wireless Charger 
# Resonant Inductive Wireless Charger (1 MHz)

## Overview
Designed a resonant inductive wireless power transfer system to transfer electrical energy between transmitter and receiver coils without physical electrical connections.

## Working Principle
- Converted 230 V AC mains into regulated 12 V DC using a step-down transformer, rectifier, filter capacitor and Zener regulator.
- Generated high-frequency square-wave pulses using a CD40106 Schmitt-trigger oscillator.
- Used an IRF510 MOSFET switching stage to excite the transmitter LC resonant circuit.
- Transferred energy through magnetic coupling between tuned transmitter and receiver coils.
- Converted the received AC voltage into regulated 5 V DC using a bridge rectifier, filter capacitor and 7805 regulator.

## Design Specifications
- Operating Frequency: 1 MHz (design target)
- Input Supply: 12 V DC
- Output: 5 V DC, 0.5 A (2.5 W target)
- Transmitter/Receiver Coil: 55 µH
- Resonant Capacitor: Approximately 460 pF (calculated)

## Key Components
CD40106, IRF510 MOSFET, Copper Coils, LC Capacitors, Bridge Rectifier and 7805 Voltage Regulator.

## My Contribution
Worked on circuit integration, understanding transmitter and receiver operation, and project documentation.

## Key Concepts
Electromagnetic Induction | Resonant Coupling | LC Resonance | High-Frequency Switching | Power Electronics
