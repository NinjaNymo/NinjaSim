# NinjaSim
A repository for flight simulation stuff, ranging from hardware designs, firmware for said designs, keybind configurations and helpfull scripts.

- `hw/` store KiCad hardware designs and mechanical models.
- `fw/` store firmware for hardware designs.
- `cfg/` store simulator keybinds, HOTAS configurations and OpenTrack profiles. 
- `tools/` store scripts etc.

## Relevant Repostories
- [`NinjaEcadLib`](https://github.com/ninjanymo/ninjaecadlib) - Component library for all hardware designs.
- [`NinjaSim-CDT`](https://github.com/ninjanymo/ninjasim-cdt) - Documentation on how to integrate custom projects into Virpil Control's CDT range of products.

# Overview

## NinjaSim LED Power Board
An adjustable constant current LED driver board desiged for driving three external series IR LEDs for OpenTrack head tracking.

Adjustable current regulation is achieved through an anlog _Voltage-to-Current_ (V-I) regulator. Battery charging is achieved through TI's BQ25185 integrated charger IC where low charging currents are set for safe operation.

Both versions are 2-layered designs with conservative constraints and make extensive use of JLCPCB _Basic Parts_ for cost effective manufacturing.

The two versions differ only in form factor and connector choices.


### `hw/nsim-lpb-v1`
<p align="center">
  <img src="hw/nsim-lpb-v1/docs/nsim-lpb-v1_top.png" width="45%" alt="Before">
  <img src="hw/nsim-lpb-v1/docs/nsim-lpb-v1_bottom.png" width="45%" alt="After">
</p>

### `hw/nsim-lpb-v2`
<p align="center">
  <img src="hw/nsim-lpb-v2/docs/nsim-lpb-v2_top.png" width="36%" alt="Before">
  <img src="hw/nsim-lpb-v2/docs/nsim-lpb-v2_bottom.png" width="36%" alt="After">
</p>


## NinjaSim CDT Breakout Board
Replacements for the stock POGO boards on the VPC CDT Aeromax flight stick.
See [`NinjaSim-CDT`](https://github.com/ninjanymo/ninjasim-cdt).

Adds ESD protection for worry-free tinkering as the CDT Aeromax does not implement any.

V1 keeps the POGO pads while adding holes for easier soldering. V2 replaces interface with JST ZH-series connector.

### `hw/nsim-cdt-bob-v1`
<p align="center">
  <img src="hw/nsim-cdt-bob-v1/docs/nsim-cdt-bob-v1_top.png" width="30%" alt="Before">
  <img src="hw/nsim-cdt-bob-v1/docs/nsim-cdt-bob-v1_bottom.png" width="30%" alt="After">
</p>

### `hw/nsim-cdt-bob-v2`
<p align="center">
  <img src="hw/nsim-cdt-bob-v2/docs/nsim-cdt-bob-v2_top.png" width="30%" alt="Before">
  <img src="hw/nsim-cdt-bob-v2/docs/nsim-cdt-bob-v2_bottom.png" width="30%" alt="After">
</p>

## NinjaSim X27.168 Driver Board
A TI DRV8833 based driver board for the Juken Swiss Tech X27.168 bi-polar stepper motor.

### `hw/nsim-xdb-v1`
<p align="center">
  <img src="hw/nsim-xdb-v1/docs/nsim-xdb-v1_top.png" width="30%" alt="Before">
  <img src="hw/nsim-xdb-v1/docs/nsim-xdb-v1_bottom.png" width="30%" alt="After">
</p>