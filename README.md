# X-band RHCP Patch Array for a CubeSat

A 4×4 right-hand circularly polarised microstrip patch array at 10.45–10.50 GHz, designed for the X-band link of CHESS, the EPFL Spacecraft Team's 3U CubeSat. This was my bachelor project at EPFL (Microwaves and Antennas Group). I did the design, fabrication and measurement.

<!-- TODO: add a photo, then remove the comment markers around the next line -->
<!-- ![Fabricated array](images/array.jpg) -->

## Key numbers

| | |
| Parameter | Value |
|---|---|
| Frequency | 10.45–10.50 GHz |
| Polarisation | RHCP |
| Layout | 4×4, built from sequentially rotated 2×2 subarrays |
| Substrate | Rogers RO4003C |
| Gain | 17 dBi |
| Axial ratio | 1.3 dB (measured) |
| Tools | Ansys HFSS, anechoic chamber, VNA |

## Design

- **Sequential rotation:** each 2×2 subarray rotates its elements by 0/90/180/270°, and the feed applies matching phase offsets. This keeps the circular polarisation clean across the band.
- **Feed network:** a custom microstrip network that splits power equally to all 16 patches with the right phase offsets. It keeps every junction matched and fits within the CubeSat's size constraints. This was the hardest part of the project.

<!-- TODO: add an HFSS screenshot, then uncomment -->
<!-- ![HFSS model](images/hfss_model.png) -->

## Fabrication and measurement

Fabricated in-house at EPFL and measured in the anechoic chamber.

<!-- TODO: add the plots you have, e.g. S11, radiation pattern, axial ratio vs frequency (simulated vs measured) -->
<!--
![S11](plots/s11.png)
![Radiation pattern](plots/pattern.png)
![Axial ratio](plots/axial_ratio.png)
-->

## What I'd do differently

I tuned the design with every HFSS sweep run by hand. Next time, I'd script the whole optimisation loop in Python.

## Contents

- [Full bachelor report (PDF)](Report_X-Band.pdf)
<!-- - `images/`, `plots/`: photos and results -->
<!-- - `hfss/`: HFSS project (only if the team/lab is OK with sharing it) -->

## Author

Orhun Efe Çiloğlu, MSc Electrical Engineering, EPFL · [LinkedIn](https://www.linkedin.com/in/orhunefeciloglu)
