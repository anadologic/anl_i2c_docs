# I²C reproducibility

Version 1.0.1 leaves every RTL, testbench, driver, firmware, constraint and board design file of v1.0.0 unchanged. It adds the checks below. The [v1.0.0 rebuild](#v100-independent-implementation) remains the record for the FPGA images, which were not rebuilt for v1.0.1.

## Input fingerprints

For each group, hash the files in ascending path order. For each file, use its repository-relative path with forward slashes, one zero byte and the contents with LF line endings. The [verification report](verification.md) gives a separate digest for the RTL, simulation scripts and testbenches.

| Input group | Files | SHA-256 |
| --- | ---: | --- |
| `rtl` | 10 | `166c63e482e0b48aead21088c818ef7d1772f1fe2050af96817f21dc3b3f2cf4` |
| `build`, `examples`, `rtl`, `sim`, `sw`, `tb` | 50 | `f70ba2cda714dc77fb0ee938713523885c2409125c9f0c9977b16e5ab0b25ece` |
| `ip` | 16 | `a27019c7a29e8dcc93401a2b9035ada3ba501d5f49fdc3ed8583f191aded2305` |

The `rtl` digest is the same as in v1.0.0. The second group adds the XSim script and the IP packaging script to the 48 files of v1.0.0.

## v1.0.1 package checks

Run on 30 December 2026 with QuestaSim 10.7c, Vivado 2023.2 and Python 3.13.5 on the development PC, from a fresh extraction of the customer ZIP.

| Check | Result |
| --- | --- |
| File integrity | All 81 listed files matched the manifest. |
| Quick, full and native board Questa profiles | Passed with zero errors and warnings. Both merged coverage reports matched v1.0.0 byte for byte. |
| Full Vivado XSim regression and native board bench | Passed with the same test counts as Questa. |
| Fault detection | All eight injected faults and eight invalid configurations stopped at the expected assertions. The benches also rejected eight RTL copies, each with one injected fault. See the [verification report](verification.md#negative-checks). |
| C driver | Compiled for MicroBlaze with `-std=c99 -Wall -Wextra -Werror`. |

### IP Catalog packages

Each IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. Both catalog entries were instantiated, synthesized, placed and routed out of context at 100 MHz for one part in each listed family, with default parameters, 16-byte FIFOs and a 12-bit address.

| Family | Part | Master LUTs / FFs | Master setup / hold | Slave LUTs / FFs | Slave setup / hold |
| --- | --- | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 707 / 308 | +0.675 / +0.085 ns | 278 / 204 | +4.259 / +0.039 ns |
| Spartan-7 | `xc7s50csga324-1` | 704 / 308 | +0.019 / +0.093 ns | 277 / 204 | +3.936 / +0.131 ns |
| Kintex-7 | `xc7k70tfbv676-1` | 693 / 308 | +0.967 / +0.083 ns | 276 / 204 | +5.680 / +0.072 ns |
| Virtex-7 | `xc7vx485tffg1157-1` | 692 / 308 | +1.356 / +0.064 ns | 278 / 204 | +5.639 / +0.063 ns |
| Zynq-7000 | `xc7z020clg484-1` | 706 / 308 | +0.680 / +0.082 ns | 276 / 204 | +4.250 / +0.091 ns |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 682 / 308 | +3.090 / +0.052 ns | 274 / 204 | +6.542 / +0.055 ns |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 682 / 308 | +5.511 / +0.044 ns | 273 / 204 | +7.939 / +0.028 ns |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 682 / 308 | +4.934 / +0.022 ns | 273 / 204 | +7.451 / +0.027 ns |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 682 / 308 | +5.038 / +0.041 ns | 273 / 204 | +7.244 / +0.015 ns |

These runs contain the peripheral alone. They cover paths between registers and exclude paths through the ports, so slack in a complete design will differ. The master has a long path through its FIFO space check. Before placement Vivado estimated negative slack for it (−1.009 ns on Artix-7, −1.239 ns on Spartan-7, −1.357 ns on Zynq-7000), and routing recovered it. The Spartan-7 result of +0.019 ns leaves almost no margin, so choose a faster speed grade or a lower clock there if the device is heavily used. These results make no claim about hardware behavior. Only the Artix-7 design ran on a board, using the same VHDL as module references.

The MicroBlaze example was also assembled with both catalog IPs in place of the module references. The block design validated, and the unchanged v1.0.0 firmware ran on it in Vivado XSim. The trace checker verified two mailbox samples at 100 and 400 kHz with 12 master and 10 slave ISR entries, matching v1.0.0. This is a behavioral simulation. The supplied board example still uses module references.

## v1.0.0 independent implementation

The v1.0.0 delivery contained 48 files in `build`, `examples`, `rtl`, `sim`, `sw` and `tb`. Their combined SHA-256 is `3ede6812afa4649136219fc9dbce4ca9e76bfefd0ffd2a1cbc0775688d691ca2`.

On 28 December 2026 both Nexys A7-100T projects were regenerated with Vivado and Vitis 2023.2 on Windows. The clean build used an archive of the 48 inputs above, extracted to a separate directory on the same workstation. Every extracted input matched the v1.0.0 customer ZIP byte for byte. No generated project, simulation library, board bitstream or firmware binary was copied into the new build.

| Build | Native setup / hold | AXI system setup / hold | AXI master LUTs / FFs | AXI slave LUTs / FFs |
| --- | --- | --- | --- | --- |
| Original hardware test | +1.475 / +0.049 ns | +0.611 / +0.035 ns | 624 / 307 | 279 / 204 |
| Independent rebuild | +1.475 / +0.049 ns | +0.261 / +0.014 ns | 629 / 307 | 279 / 204 |

Both implementations met 100 MHz. The native system used 1,520 LUTs and 1,961 flip-flops in both builds. The full MicroBlaze system changed from 4,285 LUTs and 3,686 flip-flops to 4,294 LUTs and 3,685 flip-flops. Both MicroBlaze builds used 33 RAMB36 blocks and three DSPs. The worst AXI system pad-enable slack changed from +1.009 ns to +0.815 ns. Both rebuilt designs passed the six-pin synchronizer checks. The AXI methodology report retained one `TIMING-9` warning. The detailed CDC report with waivers disabled listed 19 informational `CDC-3` entries.

The rebuilt processor system regenerated its hardware platform, standalone BSP, firmware and boot bitstream. After the hardware build, the host shell stopped during the transition to Vitis. The firmware build and XSim test completed using `python build/axil.py --firmware-only --simulate` on that fresh platform. The ELF hashes differ. The 7,176-byte load images extracted with `mb-objcopy -O binary` match exactly.

| Rebuild artifact | SHA-256 |
| --- | --- |
| Native bitstream | `be7160061f4d0107a30a92c25495e5f0063a70c97e8cb90cc9fd742867ab320d` |
| Native VIO probes | `2739ea3a1cce80a64295064e74bfb41a837cbfa3e6c78daecaf6d10dac378076` |
| AXI base bitstream | `f14f127b20aad7e693a626b293292b7ab5cc8b4d0707410758f77f91a7e28010` |
| AXI boot bitstream | `6210f719fa0672822ebe99b01d388e10d8c16dc6bc7e43d2af61fa8eb7b89ecf` |
| Firmware ELF | `e4f97302819c4c9a77df14feeada50199b78eebff23c04759acdf83a0907cc6f` |
| Firmware load image, both builds | `d337bc8d90806ee9506af621e55636f098bf1f64a03784187fecca7e40cdc4f1` |

The [original hardware results](validation.md) refer to the first set of images. The rebuild was checked offline and adds no physical test samples. Bitstream timestamps and implementation differences can change file hashes.

### Simulation and package checks

| Check | Result |
| --- | --- |
| QuestaSim 10.7c | Quick and full regressions passed from an extracted customer archive with zero errors and warnings. The two full coverage text reports matched the originals byte for byte. |
| Negative tests | All eight injected faults and eight invalid configurations returned code 1 at the expected assertion. |
| Native board fixture | Three good passes, two expected errors and eight modeled sensor transactions. No simulation errors or warnings. |
| MicroBlaze XSim | The regenerated firmware ran at both SCL settings. The VCD checker verified two mailbox samples, 12 master and 10 slave ISR entries. |
| Driver | MicroBlaze GCC compiled the extracted C driver with `-std=c99 -Wall -Wextra -Werror`. |
| Package integrity | All 63 files listed for v1.0.0 matched the manifest. The checker detected a changed master source in a separate copy. |

## Reproduce from the customer ZIP

1. Extract to a short, writable Windows path. Run `python verify_package.py` in the extracted root using Python 3.9 or later. This compares the supplied files against the SHA-256 manifest.
2. With Vivado 2023.2 on PATH, run `vivado -mode batch -source sim/xsim.tcl` and look for `I2C XSIM PASS profile=full`. With QuestaSim and vcover on PATH, run `vsim -c -do "do sim/run.do quick"`, then `vsim -c -do "do sim/run.do full"`. Check the exit codes and merged reports. Run `vsim -c -do "do examples/nexys_a7/test/run.do"` to exercise the native board fixture.
3. Follow the native build procedure with Vivado 2023.2. Run `python examples/validate.py native` for offline image checks.
4. Add Vitis 2023.2 and run `python build/axil.py --simulate`. This regenerates MicroBlaze hardware, firmware and the boot image and checks two simulated passes in XSim. Run `python examples/validate.py axil` to check the images offline.
5. Check the [routed pin paths](timing.md#repeat-the-checks). For physical validation, follow the board instructions in the customer package. The [board test report](validation.md) identifies the original images and programmed SCL settings. Programming over JTAG replaces the volatile FPGA configuration.
