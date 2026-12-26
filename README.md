# Smart Multi-Elevator Control System on PYNQ-Z2

A two-car, eight-floor elevator controller written in Verilog, with built-in traffic simulation. Course project for ECE2002 Digital Electronics, Shiv Nadar University (Monsoon 2026).

## Features
- Per-car scheduler (SCAN policy), movement unit and door FSM
- Dispatcher that assigns hall calls between the two cars
- Fire, emergency and overload handling
- LFSR-based traffic generator and waiting-time statistics
- AXI4-Lite register interface to the Zynq processing system
- LEDs show the selected car's floor and motion (SW0 selects the car)

## Demo
**Car 0 at floor 1, moving** (LD0 and LD3 lit)

<img src="docs/board_floor1_moving.png" alt="Board showing car 0 moving at floor 1" width="450">

**Car 1 stopped at floor 4** (LD2 lit)

<img src="docs/board_car1_floor4.png" alt="Board showing car 1 at floor 4" width="450">

**Register readout over JTAG after two hall calls to floor 3**

<img src="docs/xsdb_output.png" alt="XSDB output showing both cars at floor 3" width="650">

**Simulation: one call served, including the door sequence**

<img src="docs/simulation_waveform.png" alt="Vivado waveform" width="650">

## Running the simulation
1. Create a Vivado project (tested with 2025.2) for part `xc7z020clg400-1`.
2. Add the `.v` and `.vh` design files as design sources and the `tb_*.v` files as simulation sources.
3. Set `tb_demo` as the simulation top and run all. It pauses between phases, so use `run all` to continue.

## Running on the board
The design was driven from a PC over JTAG using XSDB:
1. Load the bitstream with `fpga -file <path to .bit>`.
2. Source `ps7_init.tcl`, then run `ps7_init` and `ps7_post_config`.
3. Source `elevator_xsdb.tcl`, then run `selftest`, `hall 3 up` and `show`.

The bitstream and `ps7_init.tcl` come from your own Vivado build.

## Results
| Metric | Value |
| --- | --- |
| Clock | 100 MHz |
| Worst negative slack | 0.793 ns |
| LUTs (after implementation) | 1,292 (about 2%) |
| Flip-flops (after implementation) | 2,078 (about 2%) |

## Limitations
- Fire, emergency, overload and auto-traffic were verified in simulation only.
- The board demo used an earlier build than the one reported above.

## Team
- **Nadine Faith Balaji:** elevator car module (scheduler FSM, movement unit, door FSM) and testbench; hardware bring-up and debugging with Mridhula
- **Mohammed Affanulla Shariff:** request memory, dispatcher, safety layer
- **Mridhula Karthikeyan:** integration, traffic generator, statistics, AXI register map, demo, report; hardware bring-up and debugging with Nadine
