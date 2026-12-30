# Mud Fuzz — Custom Guitar Fuzz Pedal

A custom analog guitar silicon fuzz pedal developed as a personal electrical engineering project, from PCB design to physical assembly.

## Overview

Mud Fuzz is a transistor-based guitar fuzz pedal designed to produce an muddy and fuzzy adjustable distortion through an analog circuit.

This repository project contains the circuit specifications and printed circuit board design needed to replicate my pedal, as well as component selections and more.

## Technical Specifications

| Specification | Details |
|---|---|
| Circuit type | Analog transistor-based fuzz |
| Transistors | 2 × 2N3904 NPN |
| Power supply | 9 V DC, center-negative |
| PCB dimensions | 45 × 75 mm |
| PCB construction | Two-layer FR-4 |
| Controls | Fuzz, Tone and Volume |
| Switching | 3PDT mechanical true bypass |
| Input / Output | 6.35 mm mono audio jacks |
| Indicator | Effect-engaged LED |
| Design software | KiCad |

## Circuit Design

The circuit incorporates several functional sections:

- Two-transistor amplification.
- Adjustable fuzz intensity.
- Adjustable output volume.
- Reverse-polarity protection.
- Mechanical true-bypass switching.
- LED fuzz on/off.

The circuit schematic was developed in KiCad, with particular to integrating with external components.

## Manufacturing and Assembly

Following PCB fabrication, the electronic components were manually soldered onto the board.

The enclosure was fitted with three potentiometers, a footswitch, an LED, two audio jacks and a DC power connector. These components were then connected to the PCB using insulated wiring.

## Tools and Equipment used for this project

- KiCad
- Digital multimeter
- Soldering iron
- Oscilloscope

## Credit

Designed and built by **Aodan Bowie**  
Electrical Engineering Student — Concordia University
2026
