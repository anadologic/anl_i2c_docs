# AnadoLogic I²C release notes

## 1.0.1 · 30 December 2026

The RTL, testbenches, C driver, firmware, board designs and register map are identical to 1.0.0. Existing designs need no change.

- **Simulation in Vivado.** A new script runs the quick or full regression and the native board bench in Vivado XSim 2023.2. The test counts match QuestaSim. See the [verification report](reports/verification.md#vivado-xsim-regression).
- **Vivado IP Catalog.** The AXI4-Lite master and slave are supplied as packaged IPs with configuration dialogs, clock, reset and level-interrupt interfaces. See the [package checks](reports/reproduction.md#ip-catalog-packages), including routed timing for nine AMD families.
- **License.** Individuals can now purchase the IP as well as organizations. The text states that projects, products, units, sites and locations are unlimited and that redistribution, resale and sharing are prohibited. It adds a limitation of liability and governing law. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

## 1.0.0 · 28 December 2026

The first release includes independent VHDL-93 master and slave engines, optional bidirectional pin wrappers, two 32-bit AXI4-Lite peripherals and a C driver. The [datasheet](docs/anl_i2c_datasheet.pdf) covers ports, register fields, timing and an example sensor read.

- The [native master](docs/native.md#master) supports counted reads and writes, address probes, repeated START, timeouts and four speed selections. The [slave](docs/native.md#slave) supports a selectable address, receive refusal and bounded clock stretching.
- Each [AXI4-Lite peripheral](docs/axil.md) adds independent byte FIFOs, programmable watermarks, event flags and a level interrupt.
- The Nexys A7-100T examples use a VHDL sequencer or a MicroBlaze application with two interrupts.

### Tested configurations

| Evidence | Scope |
| --- | --- |
| [QuestaSim](reports/verification.md) | Eight benches, four modes, independent behavioral peers, linked RTL, fault injection and invalid configurations. |
| [Implementation](reports/timing.md) | Vivado 2023.2, XC7A100T, 100 MHz. [Utilization](reports/utilization.md) separates I²C instances and complete systems. |
| [Hardware](reports/validation.md) | 20 native and 20 AXI4-Lite logged passes at the 100 and 400 kHz settings on the onboard ADT7420. |
| [Reproduction](reports/reproduction.md) | Independent build results and customer archive checks. |

### Known limitations

- Single master and ordinary 7-bit addressing. The engines omit arbitration, automatic bus clear, 10-bit addressing and SMBus packet error checking.
- Reserve native receive capacity before launch. An AXI master read must fit in the available RX FIFO space. A slave without data can stretch SCL and then return `0xFF` on underrun.
- The High-speed phase needs an external switched current source. A 100 MHz clock gives an ideal 3.333 MHz. Verify clock, filter and pad timing at the intended bus load.
- Fast-mode Plus and High-speed have simulation evidence only. Pin-level timing, external jumper operation and temperature accuracy were outside the board measurements.
- The customer package supplies source and scripts. Install the vendor tools separately to regenerate projects, firmware binaries and bitstreams. The included commercial license governs use of the purchased source.
