# Mud Fuzz — Custom Guitar Fuzz Pedal

A custom analog guitar silicon fuzz pedal developed as a personal electrical engineering project, from PCB design to physical assembly.


<p align="center">
  <img src="images/mud-fuzz-off.jpg" width="45%" alt="Mud Fuzz bypassed">
  <img src="images/mud-fuzz-on.jpg" width="45%" alt="Mud Fuzz engaged">
</p>

<p align="center">
  <em>Mud Fuzz — bypassed and engaged</em>
</p>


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
| Input / Output | 2 x 6.35 mm mono audio jacks |
| Indicator | Effect-engaged LED |


## Circuit Design

- Two-transistor amplification.
- Adjustable fuzz intensity.
- Adjustable output volume.
- Reverse-polarity protection.
- Mechanical true-bypass switching.
- LED fuzz on/off.

The circuit schematic and PCB layout were developed in KiCad, with particular attention to component selection and integration with external components.

## Manufacturing and Assembly

Following PCB fabrication, the electronic components were manually soldered onto the board.

The enclosure, which is a pre-made 125B aluminum enclosure, was fitted with three potentiometers, a footswitch, an LED, two audio jacks and a DC power connector. These components were then connected to the PCB using insulated wiring.

## Tools and Equipment used for this project

- KiCad
- Digital multimeter
- Soldering iron
- Oscilloscope
- A power drill (to drill the holes in the enclosure)

## Credit

Designed and built by **Aodan Bowie**  
Electrical Engineering Student — Concordia University
2026
