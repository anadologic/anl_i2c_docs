# I²C v1.0.0 reproducibility

The delivery contains 48 files in `build`, `examples`, `rtl`, `sim`, `sw` and `tb`. Their combined SHA-256 is `3ede6812afa4649136219fc9dbce4ca9e76bfefd0ffd2a1cbc0775688d691ca2`. For each file in ascending path order, hash its repository-relative path with forward slashes, one zero byte and the contents with LF line endings. The [verification report](verification.md) gives a separate digest for just the RTL, simulation macro and testbenches.

## Independent implementation

On 28 December 2026 both Nexys A7-100T projects were regenerated with Vivado and Vitis 2023.2 on Windows. The clean build used an archive of the 48 inputs above, extracted to a separate directory on the same workstation. Every extracted input matched the customer ZIP byte for byte. No generated project, simulation library, board bitstream or firmware binary was copied into the new build.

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

## Simulation and package checks

| Check | Result |
| --- | --- |
| QuestaSim 10.7c | Quick and full regressions passed from an extracted customer archive with zero errors and warnings. The two full coverage text reports matched the originals byte for byte. |
| Negative tests | All eight injected faults and eight invalid configurations returned code 1 at the expected assertion. |
| Native board fixture | Three good passes, two expected errors and eight modeled sensor transactions. No simulation errors or warnings. |
| MicroBlaze XSim | The regenerated firmware ran at both SCL settings. The VCD checker verified two mailbox samples, 12 master and 10 slave ISR entries. |
| Driver | MicroBlaze GCC compiled the extracted C driver with `-std=c99 -Wall -Wextra -Werror`. |
| Package integrity | All 63 files matched the manifest. The checker detected a changed master source in a separate copy. |

## Reproduce from the customer ZIP

1. Extract to a short, writable Windows path. Run `python verify_package.py` in the extracted root using Python 3.9 or later. This compares the supplied files against the SHA-256 manifest.
2. With QuestaSim and vcover on PATH, run `vsim -c -do "do sim/run.do quick"`, then `vsim -c -do "do sim/run.do full"`. Check the exit codes and merged reports. Run `vsim -c -do "do examples/nexys_a7/test/run.do"` to exercise the native board fixture.
3. Follow the native build procedure with Vivado 2023.2. Run `python examples/validate.py native` for offline image checks.
4. Add Vitis 2023.2 and run `python build/axil.py --simulate`. This regenerates MicroBlaze hardware, firmware and the boot image and checks two simulated passes in XSim. Run `python examples/validate.py axil` to check the images offline.
5. Check the [routed pin paths](timing.md#repeat-the-checks). For physical validation, follow the board instructions in the customer package. The [board test report](validation.md) identifies the original images and programmed SCL settings. Programming over JTAG replaces the volatile FPGA configuration.
