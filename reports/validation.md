# I²C on the Nexys A7-100T

**28 December 2026 · Vivado and Vitis 2023.2 · QuestaSim 10.7c · Windows**

Both designs generated bitstreams for `xc7a100tcsg324-1` and met their 100 MHz timing constraints. **The native and MicroBlaze AXI4-Lite designs passed on a physical Nexys A7-100T.**

[Timing](timing.md) · [Utilization](utilization.md) · [Reproduction](reproduction.md) · [IP regression](verification.md)

## Hardware tests

These results were recorded for v1.0.0. Version 1.0.1 changes no RTL, driver, firmware or board design file, so they apply to it as well. The board tests were not repeated for v1.0.1.

On 28 December 2026, the validation runner identified one Digilent Nexys A7-100T and programmed the two images below in sequence over USB-JTAG. The onboard ADT7420 at 7-bit address `0x4B` returned ID `0xCB` (silicon revision 3) in every logged sample. Both runs returned exit code 0. The [40 sample records](nexys_a7_20261228.csv) include the raw temperature words and the available interrupt counts.

| Design | SCL setting | Samples passed | Observed temperature |
| --- | ---: | ---: | ---: |
| Native | 100 kHz | 10/10 | 24.3750–24.4375 °C |
| Native | 400 kHz | 10/10 | 24.3750–24.4375 °C |
| AXI4-Lite | 100 kHz | 10/10 | 24.5625–24.6250 °C |
| AXI4-Lite | 400 kHz | 10/10 | 24.5000–24.6250 °C |

Each pass checked the FPGA master/slave exchange (`0xA5` written and `0x5A` returned) before the sensor ID and two-byte temperature reads. The native VIO reset cleared both counters and the failure count stayed at zero for passes 1–20. The AXI runner waited for both rates to finish the boot checks, then logged passes 2–21. The final cumulative interrupt counts were 126 master and 105 slave entries. The firmware reported no errors. The runner verified the FIFO, loopback and sensor check bits and the interrupt flags.

## Method and data format

Each pass started with the FPGA slave at `0x52`. The master wrote one byte, issued a repeated START and read the delayed response. It then switched to the onboard sensor, wrote pointer `0x0B` and read the ID with a repeated START. A separate combined transfer to pointer `0x00` read the temperature high byte and low byte, with an ACK after the first byte and NACK after the second.

The [board manual](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf#page=27) identifies the sensor address. For `0x4B`, the wire address bytes are `0x96` and `0x97`. The ID check masks bits 7:3 and compares them to `0xC8`. Bits 2:0 give the revision. For the [ADT7420](https://www.analog.com/media/en/technical-documentation/data-sheets/ADT7420.pdf) in its power-on 13-bit format, discard the bottom three bits of the temperature word and divide the signed 13-bit count by 16. For example, `0x0C30` gives 390 counts or 24.375 °C.

The CSV has one row per logged pass. Sequence numbers are local to the design. The last two columns count cumulative interrupt service entries and are blank for native VHDL. The AXI counts include the first pass before logging. The CSV's SHA-256 with LF line endings is `5cefbab6fb52a254792990b80bd67ce21a0762ff843e3f551be1a74627dd5672`.

To repeat the runs, follow the board procedure in the customer package. The two commands were `python examples/validate.py native --program --samples 20` and `python examples/validate.py axil --program --samples 20`. Programming replaces the volatile FPGA configuration.

## Scope

The JTAG logs do not identify the PCB revision or SW0 position. External Pmod wiring and visual display operation remain unverified. The rates are programmed settings. These tests do not measure clock periods, pin rise times, electrical margins or absolute temperature accuracy. Fast-mode Plus and High-speed remain simulation-only.

## Simulated board tests

The native Questa bench completed at 10.220225 ms with zero errors and zero warnings. It observed eight modeled sensor transactions, three successful passes, an unexpected manufacturer ID and an address NACK. It exercised recovery, reset, the internal and jumper paths, slave stretching and the display for +25.0 and −5.5 °C. These are test vectors.

XSim booted the release ELF in the generated MicroBlaze system. The modeled sensor returned ID `0xCB` and temperature word `0x0C80`. The two passes used 100 and 400 kHz. The application verified both FIFOs, received `0xA5` at the slave and read `0x5A` back at the master. The test reached the second result before the simulation stopped at 1.75 ms. The VCD checker verified two mailbox snapshots, 12 master ISR entries, 10 slave ISR entries and completion flags `0x0F`. UpdateMEM embedded the identical ELF in the boot bitstream.

Both offline image checks passed. Mocked Tcl responses also exercised the success and failure paths in both JTAG scripts before the hardware runs.

## Image identification

These SHA-256 hashes identify the generated files from this build. Vivado embeds build timestamps, so later bitstreams can have different hashes.

| File under `out/build/` | SHA-256 |
| --- | --- |
| `nexys_i2c.bit` | `6bd08625a42046102d4d0caaee4fd6ffc30f06b154d26b3e0e896ee74365ae04` |
| `nexys_i2c.ltx` | `2739ea3a1cce80a64295064e74bfb41a837cbfa3e6c78daecaf6d10dac378076` |
| `axil/nexys_axil.bit` | `b82246b71358a6df6a44394c92e7b12feb5f8bd652c9dee65a2eee706283a6b1` |
| `axil/i2c.elf` | `474ab1093568c9d1b734a03c92440006acbfe6b512053815df86a17d50dcde00` |
| `axil/nexys_axil_boot.bit` | `99898e2bba561f01c2bfb0f1eabd66411181cbc26c3a9b1d28414db6944ccd6c` |
