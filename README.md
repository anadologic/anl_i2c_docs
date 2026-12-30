# AnadoLogic I²C

**I²C master and slave for native VHDL designs and AXI4-Lite systems**

`anl_i2c` · v1.0.1 · 30 December 2026

[**Open the datasheet (PDF)**](docs/anl_i2c_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Read a sensor register with a repeated START, probe a target address or respond to a controller using a programmable 7-bit address. The master and slave can be instantiated independently. Both use VHDL-93 and support Standard, Fast, Fast-mode Plus and High-speed operation on a single-master bus. The package includes the source, Vivado IP Catalog packages for both AXI4-Lite peripherals and self-checking tests for Vivado XSim and QuestaSim.

![A native logic interface or AXI4-Lite registers and byte FIFOs connect to an I²C engine and open-drain pins.](docs/images/architecture.svg)

## Integration

| | Native master or slave | AXI4-Lite master or slave |
| --- | --- | --- |
| Host | Synchronous logic, no CPU required | 32-bit memory-mapped registers and C driver |
| Byte handling | TX ready/valid and RX completion pulse | Independent TX and RX FIFOs, 16 bytes each by default |
| Master command | Address, direction, count and STOP flag | Program TRANSFER, then launch with COMMAND |
| Slave | Address and enable sampled at START | Software-selectable address, threshold interrupts |
| Events | One-clock pulses | Polling or one active-high level interrupt per peripheral |

### Native interfaces

Use the optional bidirectional wrappers for direct SCL and SDA connections or connect the separate line inputs and pull-low enables to your own open-drain drivers. Sample the actual pin levels and provide external pull-ups. The slave can stretch SCL while waiting for a response. The master reports NACK, timeout and bus conflicts.

The default master setting is 100 kHz. A 100 MHz clock gives ideal rates of 100 kHz, 400 kHz, 1 MHz and 3.333 MHz. High-speed entry uses a 400 kHz controller code and requires an external switched SCL current source. See [clock selection and electrical requirements](docs/native.md#high-speed-mode).

## What was tested?

**40 of 40 logged hardware passes succeeded** on a Nexys A7-100T. Each pass checked the FPGA slave exchange and read the onboard ADT7420 at `0x4B`. All ID reads returned `0xCB`, revision 3. The firmware recorded 126 master and 105 slave interrupt entries by the end of its run.

| Programmed SCL | Native | MicroBlaze AXI4-Lite |
| --- | --- | --- |
| 100 kHz | 10/10 passed | 10/10 passed |
| 400 kHz | 10/10 passed | 10/10 passed |
| Fast-mode Plus and High-speed | RTL simulation | RTL simulation |

![Register read at address 0x4B with a repeated START and one-byte ID response.](docs/images/timing.svg)

The board runs checked functional transfers. They did not measure the SCL frequency, rise times or electrical margins. The faster modes require separate hardware validation on a suitable bus.

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [Utilization](reports/utilization.md) | The AXI master used 624 LUTs and 307 flip-flops. The AXI slave used 279 LUTs and 204 flip-flops. Both counts include the two 16-byte FIFOs per peripheral. |
| [Post-route timing](reports/timing.md) | Both complete designs met 100 MHz in Vivado 2023.2. Review pad delays, clock crossings and warnings. |
| [Verification](reports/verification.md) | The regression passes in QuestaSim and Vivado XSim. QuestaSim measured 92.95% RTL code coverage by file. Inspect traffic, fault cases and coverage gaps. |
| [Hardware validation](reports/validation.md) | Loopback, repeated START, ID, temperature and interrupt checks. [All 40 samples in CSV](reports/nexys_a7_20261228.csv). |
| [Reproduction](reports/reproduction.md) | Clean builds, simulation checks using the delivery sources and routed timing of the IP Catalog packages in nine AMD families. |

## Commercial package

Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it. The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law.

The customer ZIP contains the same license, synthesizable RTL, the IP Catalog packages, self-checking tests, a C driver, firmware, both board examples and build scripts. This repository contains public documentation and test results. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact the engineering team](mailto:info@anadologic.com)
