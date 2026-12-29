# Instrumentation Controller T4.1 Gen III

SPI Instrumentation Project: Teensy 4.1 controller board with 3.3 V (500 mA) and over-current-protected 5 V power distribution.

This board provides standardized interfaces for our instrumentation cards, spare digital/analog I/O and external synchronization pins, a 2.048 V precision reference, 3.3 V `VD` (500 mA capacity), and current-limited 5 V power compatible with the inductive filtering used on our high-precision cards.

A key design feature is that control and chip-select (`CS`) signals on both keyed connectors route to FlexPWM submodules to support deterministic timing.

- **20-pin keyed connector:** Matches our CCD sensor boards and other digital-control cards, carrying SPI, digital control lines (`SH`, `ICG`, `CLK` for CCD boards), and `VD` for ADC/DAC/TDC and digital interfaces.
- **12-pin keyed connector:** Provides SPI and `VD` matching the SPI/`VD` subset of the 20-pin connector.

## Repository Contents & Firmware

This repository contains fabrication-ready Gerbers, schematics, and BOMs (raw KiCad source files are withheld to preserve verified analog signal integrity). Firmware lives in each instrumentation card's repository and selects T4.1 vs. T4.0 behavior via MCU recognition macros.

## Usage & Licensing

Free for academic, lab, and personal non-commercial use. **No commercial use, resale, or manufacturing is permitted without prior written permission** (authorized manufacturing/distribution agreements are handled separately). Provided as-is with no warranty or guarantee of suitability for any purpose.

Questions are welcome as bandwidth permits. If this work helps your research, please consider using the GitHub **Sponsor** button to support open instrumentation for open science.

<div align="center">
  <img src="Controller_T41_Rev3_3dmodel.jpg" width="46%" alt="Controller T4.1 Gen-III 3D render">&nbsp;&nbsp;
  <img src="Controller_T41_Rev3_assembled.jpg" width="46%" alt="Controller T4.1 Gen-III assembled board">
</div>