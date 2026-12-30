# Native and AXI4-Lite I²C verification report

**PASS · 30 December 2026 · QuestaSim 10.7c and Vivado XSim 2023.2, 64-bit Windows**

The RTL and benches of v1.0.1 are identical to v1.0.0. The quick and full Questa profiles each returned exit code 0 with zero errors and zero warnings, and both profiles passed in XSim. For v1.0.1 the full Questa run was repeated from an extracted customer archive. The two merged text coverage reports matched v1.0.0 byte for byte.

The SHA-256 digest of the 22 files in `rtl`, `tb` and `sim` is `29ee09380e1f353f248fb775830b8b10ec888b13649f13cc81eb72d235848b2e`. The digest covers each sorted repository-relative path with forward slashes, a zero byte and the file contents with LF line endings, concatenated in that order.

## Reproduction

From the customer package root with QuestaSim and `vcover` on `PATH`, run the following commands.

- `vsim -c -do "do sim/run.do quick"`
- `vsim -c -do "do sim/run.do full"`

The macro creates isolated work libraries. It compiles RTL with `vcom -93 -lint -check_synthesis -pedanticerrors +cover=bsceft` and bench code with `vcom -2008`. The simulator uses 1 ps resolution and each bench has a watchdog. The full run ends with `I2C REGRESSION PASS full`.

Each profile saves `questa.log`, individual UCDBs and text reports under `out/sim/<profile>/`. Quick and full also save `i2c.ucdb`, `coverage.txt` and `coverage_details.txt`. Substitute `master`, `slave`, `link`, `io`, `fifo`, `master_axil`, `slave_axil` or `axil_link` to run a single full bench.

## Vivado XSim regression

The XSim script runs the same eight benches as Questa, followed by the native board bench. Every count printed by the benches was identical in both simulators. XSim supplies no coverage figure here.

Run `vivado -mode batch -source sim/xsim.tcl` from the repository root, or add `-tclargs quick` for a short run. Look for `I2C XSIM PASS`. XSim itself can exit with code 0 after a failed assertion, so the script checks the transcript, counts the completed cases and sets the exit code.

## Full regression

The wire-level benches use resolved SCL and SDA with weak pull-ups. The I²C model and AXI driver are independent of the RTL. The standalone benches use external behavioral peers. Both link benches connect real RTL on both ends.

| Bench | Checked traffic and outcomes | Last check |
| --- | --- | ---: |
| Master | 45 completed commands, 31 frame ends, 268 ACKed writes, 276 reads, two additional commands interrupted by reset | 13.078275001 ms |
| Slave | 20 address matches, 19 frame ends, 264 received bytes, 268 transmitted bytes, one underrun and one overrun | 16.858664999 ms |
| Link, 10 ns master clock | 71 commands, 269 writes, 280 reads, 45 stretches | 15.254995001 ms |
| Link, 80 ns master clock | 31 commands, 93 writes, 116 reads, 22 stretches | 5.950600001 ms |
| Link, 81 ns master clock | 15 commands, 40 writes, 33 reads, two stretches | 2.099155501 ms |
| Bidirectional wrappers | All four modes, 528 bytes per direction, 64 High-speed stretches | 8.221247143 ms |
| FIFO | Five independent queue models, 4,096 randomized cycles each plus directed tests | 0.042285001 ms |
| AXI master | 32-bit local addresses, three-byte TX and RX queues, 400 kHz reset speed | 0.689235001 ms |
| AXI slave | 8-bit local addresses, three-byte TX and two-byte RX, 350-clock stretch limit | 0.537005001 ms |
| AXI link | 6-bit local addresses, one-byte FIFOs, 520 combined reads, 1,299 STARTs including repeated STARTs and 523 STOPs | 22.377919219 ms |

Counts include the directed fault exercises. Command totals include failed commands. Write counts exclude NACKed data. Transmitted slave bytes and link reads include the intentional `0xFF` fallback. The interrupted slave selection ends in reset without a frame-end pulse.

### AXI4-Lite

Both standalone peripherals ran at 100 MHz. Each exercised 256 randomized TRANSFER writes and readbacks covering all 16 byte strobes, independently timed AW and W, early READY and stalled B and R responses. Additional cases checked concurrent reads and writes, pre-update snapshots, invalid offsets and access directions, FIFO limits and thresholds, interrupt masks and clearing, and reset with either half of a write or both responses pending. The FIFO bench compared depths 1, 3, 7, 16 and 32 against separate queue models.

- **Master.** The peer checked the [combined register read](../docs/axil.md#combined-register-read) returning `0xCB` after recovery from stuck SCL. Other cases included a full TX replacement, multi-command reads, a launch coinciding with the final received byte, a launch using space freed on the same clock, and a stalled RX_DATA response held across another transfer. Disabled, busy and oversized launches returned `SLVERR`. The peer also exercised address-only probes, address and data NACK, an ACKed High-speed controller code, missing TX data, hold timeout and mid-frame reset.
- **Slave.** The peer checked address and enable sampling, receive refusal, threshold crossings, a stalled read during flush, repeated START, late TX refill, underrun fallback, final NACK preserving the next byte, reset while stretching and a frame-end event coincident with IRQ_CLEAR.
- **Link.** Two independent AXI buses used 9,804 ps and 8 ns clocks. The bench ran four combined transfers each in Standard and Fast modes, then 256 each in Fast-mode Plus and High-speed modes. Both faster modes covered every byte in both directions. The monitor checked address-bit periods of 1,020, 255, 102 and 30 master clocks, High-speed entry and pull-up control, and a changed speed setting between commands. Three more frames exercised full-slave RX, empty-slave TX and an unmatched address.

### Fast-mode Plus and High-speed

- **Master.** At 100 MHz the independent peer measured 560/440 ns low/high at 1 MHz and 200/100 ns in the High-speed phase. It decoded all eight controller codes at 400 kHz, including the diagnostic code, checked the required NACK, repeated START, address and data bytes, and monitored current-source control. An unexpected controller-code ACK and in-byte stretching both raised bus errors. Address NACK, a speed change during a combined frame, and the bus-free time between High-speed and Fast-mode Plus were checked separately.
- **Slave.** The external controller applied a 500/500 ns Fast-mode Plus clock and High-speed low/high pairs of 196.08/98.04, 160/135 and 235/60 ns. It exercised a reserved code overlapping the configured address, an incorrectly ACKed code, 7 ns spikes, delayed responses, repeated START and exit at STOP. The automatic filter used six samples normally and two in High-speed at 100 MHz.
- **Wrappers.** The master clock was 9,804 ps, approximately 102 MHz. The slave clock was 8 ns. The bench exchanged eight bytes per direction in Standard and Fast modes and 256 per direction in each faster mode. It counted 4,562 High-speed bits at 294.12 ns each, approximately 3.4 MHz. It checked for an extra preamble, early or missing STOP, current assist during stretching, data or event loss and actively driven highs. Removing the pull-ups confirmed high impedance. Reset during assisted SCL high released the pins and disabled the current source.
- **Configuration.** Two additional native masters with `speed_i` omitted used 1 MHz and 3.4 MHz defaults. The monitor decoded their first frame through address NACK. Each 80 ns and 81 ns link also rejected both unsupported faster modes before START. Those four rejected requests are separate from the link traffic totals.

### Master against a target model

- At 100 MHz the peer checked every ideal SCL low and high interval for the nominal 100 kHz and 400 kHz settings. The measured pairs were 5,620/4,380 ns and 1,400/1,100 ns. Checks included bus-free time, START hold, repeated START and STOP setup, SDA stability, pin direction and ACK ownership.
- The ADT7420-style vectors wrote pointer `0x0B` to address `0x48`, repeated START and read `0xCB`. A second vector wrote pointer `0x00` and read synthetic bytes `0x0C 0x80`. The peer checked ACK on the first temperature byte and NACK on the last. These are simulated responses.
- Swept all 256 payload values in each direction, chained a read to a different target, and issued address-only probes. Checked changed command inputs after acceptance, simultaneous and mid-frame divider writes, and rejected divider values 0 and 249. The maximum divider test resets during the initial delay. The 65,535-byte request exercises address NACK before its payload.
- Exercised 2.5 µs data and 1.3 µs ACK stretches, delayed TX and follow-up commands, address and data NACK, and a 1,200-clock timeout. Tested stuck SCL and SDA, a disconnected SCL output, blocked repeated START and STOP, and conflicts during START, data and STOP. Checked release, event pulses, retained RX data and recovery after reset.

### Slave against a controller model

The slave ran at 100 MHz with two synchronizer stages, six filter samples and a 350-clock stretch limit. The peer varied phase, swept all 128 address encodings against one enabled address and tested disabled operation, address changes, repeated START, interrupted bytes and reset while stretching. It exercised 1,300/1,200 ns and 5,200/4,800 ns low/high intervals.

All 256 byte values ran in both directions. Additional checks included 40 ns SCL and SDA spikes, full-receiver NACK, preservation of the last accepted byte, delayed replies of both first-bit polarities, setup time after stretching, underrun fill and no extra TX consumption after a master NACK.

### Master and two asynchronous slaves

The three link cases used a 400 kHz target and master periods of 250, 32 and 31 clocks respectively. Modeled return-to-high delays were 150, 80 and 0 ns. The corresponding master filter lengths were 6, 5 and 1. Both slaves shared the pins at addresses `0x48` and `0x49` with system clock periods 9.4 and 12.2 ns, synchronizer depths 2 and 3, and filter lengths 6 and 1. One slave stretched for delayed responses. The other disabled stretching.

The model checked target isolation, data order, byte counts, final NACK, address changes across repeated START, unmatched addresses, receive refusal, empty TX and bus release. Each case used xorshift32 seed `0x41DC2026` and 32, 12 or 4 randomized write/read pairs respectively, with 17 payload bytes per pair.

The 81 ns case caught a divider rounding defect. The original 16-clock low pulse measured 1,296 ns. Assigning the odd clock to the low phase gives 17 clocks or 1,377 ns. The retained monitor enforces a 1,300 ns minimum low, 600 ns minimum high, 100 ns minimum data setup and 2,500 ns minimum bit interval in all link cases. Timing references are in [NXP UM10204, section 6](https://www.nxp.com/docs/en/user-guide/UM10204.pdf).

## Negative checks

Each of these invocations deliberately terminated with exit code **1** at the expected assertion. An escaped fault returns code 2. Check the failure text as well as the exit code. Logs are under `out/sim/fault/<bench>/` or `out/sim/invalid/<case>/`.

| Argument after `do sim/run.do` | Stimulus | Observed assertion |
| --- | --- | --- |
| `fault master` | Force SDA high | Missing START |
| `fault slave` | Force SDA high | Slave bit, ACK or setup mismatch |
| `fault link` | Force SDA high on the 10 ns link | Unexpected link bus fault |
| `fault io` | Force SDA high with pull-ups removed | Reset failed to float pads |
| `fault fifo` | Force the depth-one queue ready while full | FIFO ready mismatch |
| `fault master_axil` | Force SDA high while checking release after a timeout | Bus release after stuck SCL timeout |
| `fault slave_axil` | Force SDA high | Bus occupied before START |
| `fault axil_link` | Force SDA high on the shared bus | Missing AXI link START |
| `invalid rate` | Default SCL 400,001 Hz | Rate or sampling limit |
| `invalid clock` | System clock 1 MHz with the default input pipeline | Rate or sampling limit |
| `invalid plus` | 1 MHz default with 10 MHz system clock | Rate or sampling limit |
| `invalid hs` | 3.4 MHz default with 50 MHz system clock | Rate or sampling limit |
| `invalid sync` | One synchronizer stage | At least two stages required |
| `invalid timeout` | Timeout 8 clocks with 9-clock latency | Timeout shorter than input latency |
| `invalid axil_rate` | AXI master reset speed 200 kHz | Unsupported AXI reset speed |
| `invalid axil_width` | AXI data width 64 | 32-bit AXI4-Lite data required |

For v1.0.1, eight isolated copies of the RTL each received one fault: ignored write strobes, an interrupt acknowledge that ignores its byte lane, a missing receive-space check before a read, a wrong threshold limit, a missing error response on a full TX FIFO, a suppressed address NACK event, a suppressed underrun event and an ignored FIFO flush. The quick Questa run rejected all eight with exit code 1. The XSim script was tried on the ignored write strobes and the suppressed underrun event and rejected both with exit code 1.

## Merged RTL coverage

Questa reported **92.95% total code coverage by file** with no manual exclusions. All 436 statements, 309 branches and 22 recognized FSM states were exercised.

| File | Statements | Branches | Conditions | Expressions | FSM transitions | Toggle bins |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Package | 13/13 | 12/12 | — | — | — | — |
| Input block | 15/15 | 6/6 | 4/4 | — | — | 26/29 |
| Master | 169/169 | 108/108 | 48/50 | 10/14 | 20/26 | 434/500 |
| Slave | 94/94 | 64/64 | 8/10 | 12/12 | 22/35 | 149/149 |
| Master I/O | 2/2 | 4/4 | — | — | — | 75/103 |
| Slave I/O | 2/2 | 4/4 | — | — | — | 64/86 |
| FIFO | 16/16 | 16/16 | 8/8 | 4/4 | — | 150/150 |
| Shared AXI registers | 121/121 | 93/93 | 30/30 | 19/19 | — | 636/797 |
| AXI master | 3/3 | 2/2 | — | — | — | 379/409 |
| AXI slave | 1/1 | — | — | — | — | 240/298 |

The master misses include reset from the inter-command hold, transitions inferred through shared timeout handling, and condition combinations during post-High-speed bus qualification and TX starvation. Questa credited no expression terms inside the completion procedure's timeout and conflict ORs, although the peer checked those error outputs. Slave gaps include reset and repeated START during ACK and transmit states, and selection with an insufficient High-speed slave clock. Some counter and port bits remain untoggled.

## Limits

The evidence here covers RTL simulation only. The bench checks the switched current-source enable digitally. It does not model the analog current source, sink strength or bus capacitance. The checks do not establish rise-time margins, metastability tolerance, post-route timing or sensor behavior on a board. The full maximum-length payload, maximum divider duration and 65,535-byte FIFOs were not simulated. See the [Nexys A7 report](validation.md) for separate implementation and software integration results.
