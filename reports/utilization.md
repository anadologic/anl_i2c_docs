# I²C FPGA utilization

These are the v1.0.0 board images. Version 1.0.1 leaves their RTL unchanged.

Vivado 2023.2 hierarchical utilization after routing on the Nexys A7-100T (`xc7a100tcsg324-1`, 100 MHz). The values below describe the original [hardware test images](validation.md#image-identification).

## I²C instances

| Reference design and instance | Total LUTs | Logic LUTs | LUT RAM | Flip-flops | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Native master | 362 | 362 | 0 | 132 | 0 | 0 |
| Native slave | 100 | 100 | 0 | 73 | 0 | 0 |
| AXI4-Lite master | 624 | 612 | 12 | 307 | 0 | 0 |
| AXI4-Lite slave | 279 | 267 | 12 | 204 | 0 | 0 |

Both native engines include the line synchronizers and filters. The native sequencer selects Standard or Fast mode and supplies fixed choices for some inputs. The AXI4-Lite master accepts programmable settings. Each AXI row already includes its native engine, registers, interrupt logic and two 16-byte FIFOs. Each FIFO uses six LUTs as distributed RAM. No I²C instance uses block RAM or DSPs.

## Complete designs

| Design | Total LUTs | Logic LUTs | LUT RAM | Shift LUTs | Flip-flops | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Native with VIO | 1,520 | 1,496 | 24 | 0 | 1,961 | 0 | 0 |
| MicroBlaze with AXI4-Lite | 4,285 | 4,059 | 92 | 134 | 3,686 | 33 | 3 |

Both designs include the master and slave, pin routing, controls and display. The native total includes the test sequencer and debug logic. The processor system also includes MicroBlaze, the interconnect, local memory, mailbox, interrupt controller, timer, GPIO and debug module. Neither design uses RAMB18.

Read each row independently. Vivado may optimize across hierarchy boundaries and share resources. Adding parent and child rows double counts logic. These are in-system measurements. FIFO depth, active features, target device and build options can change a new implementation.

The customer builds generate `hierarchy.rpt` and `utilization.rpt` in `out/build/` for native and `out/build/axil/` for MicroBlaze. See the [timing review](timing.md) and the [clean rebuild](reproduction.md).
