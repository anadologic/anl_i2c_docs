# I²C post-route timing

These are the v1.0.0 board images. Version 1.0.1 leaves their RTL and constraints unchanged. The [package checks](reproduction.md#ip-catalog-packages) list routed timing for the IP Catalog peripherals in nine AMD families.

Vivado 2023.2 routed both [board-tested designs](validation.md) for `xc7a100tcsg324-1` on 28 December 2026. Each met its 100 MHz system clock constraint. These results describe the full reference designs at a 10 ns period. A maximum-frequency sweep was outside the test.

## Post-route results

| Metric | Native | MicroBlaze AXI4-Lite |
| --- | ---: | ---: |
| Worst setup slack | +1.475 ns | +0.611 ns |
| Worst hold slack | +0.049 ns | +0.035 ns |
| Worst pulse-width slack | +3.750 ns | +3.750 ns |
| Total negative setup / hold slack | 0 / 0 ns | 0 / 0 ns |
| Unconstrained internal endpoints | 0 | 0 |
| Nets with routing errors | 0 | 0 |
| Worst slack on the six output-enable paths | +1.475 ns | +1.009 ns |

## Bus pad timing

Each value is the worst routed output-enable slack for that pin against the 10 ns maximum delay. The constraints control the FPGA path to the pad. The pull-up network and the external bus determine the electrical rise time.

| Pin | Function | Native | AXI4-Lite |
| --- | --- | ---: | ---: |
| TMP SCL | Sensor clock | +1.475 ns | +1.009 ns |
| TMP SDA | Sensor data | +2.004 ns | +1.339 ns |
| JA1 | Master SCL | +2.661 ns | +1.984 ns |
| JA2 | Master SDA | +2.612 ns | +1.569 ns |
| JA3 | Slave SCL | +2.663 ns | +1.339 ns |
| JA4 | Slave SDA | +2.661 ns | +1.505 ns |

## Clock crossings and warning review

- Synthesis and implementation completed without errors or critical warnings in both final runs. The shared XDC defines the 10 ns system clock, cuts asynchronous pad inputs and human-visible output paths and bounds SCL/SDA output-enable delay to 10 ns. Input and output delay notices remain for pins without a synchronous external timing reference.
- Each design retained eight I²C input synchronizer registers and four timed paths between stages. A second routed netlist check traced each of the six bus pins to exactly one expected first-stage register. The onboard sensor and JA master inputs share the master synchronizers. The JA slave inputs use their own.
- Native DRC reported three `PDCN-1569` warnings and one `RTSTAT-10` warning. Methodology reported four `LUTAR-1` warnings. The listed cells and nets belong to the generated debug hub.
- AXI DRC reported one `RTSTAT-10` warning with SmartConnect nets listed. Methodology reported two `LUTAR-1` warnings in the MicroBlaze Debug Module and one `TIMING-9` warning for an unknown clock crossing. The clock interaction report shows asynchronous JTAG and system clock groups. The detailed CDC reports, including `all_cdc.rpt` with waivers disabled, list 19 informational `CDC-3` crossings and no warning or critical crossings. The methodology warning remains visible. Native CDC reported 15 informational `CDC-3` and two informational `CDC-9` entries.

## Repeat the checks

After rebuilding both projects, inspect `timing.rpt`, `check_timing.rpt`, `route.rpt`, `pads.rpt`, `input_sync.rpt`, `methodology.rpt` and `all_cdc.rpt` under `out/build/` and `out/build/axil/`. From `out/build/` run `vivado -mode batch -notrace -log pin_check.log -journal pin_check.jou -source ../../build/check_pins.tcl` with Vivado 2023.2 on PATH. The pin check opens both routed checkpoints and verifies the first synchronizer stage for each pad.

See [area by instance](utilization.md), [independent rebuild results](reproduction.md) and [ideal SCL timing](../docs/native.md#scl-timing).
