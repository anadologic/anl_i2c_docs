# Native I²C interfaces

The master and slave are independent VHDL-93 engines. Each uses its own rising-edge system clock. The bus carries 7-bit addresses followed by a direction bit, then 8-bit bytes, MSB first. The receiver drives the ninth bit low for ACK or releases it for NACK.

A **command** runs from START or repeated START through one address and the requested payload. A **frame** can chain commands using repeated START and ends with STOP or a fault. A slave reports the end of each of its own selections, including a repeated START that changes direction or target.

## Common interface

| Port | Direction | Behavior |
| --- | --- | --- |
| `clk`, `rstn` | In | Rising-edge clock and synchronous active-low reset |
| `scl_i`, `sda_i` | In | Actual pad levels, including any contribution from the peer |
| `scl_oe_o`, `sda_oe_o` | Out | 1 pulls that line low, 0 releases it to the pull-up |
| `hs_active_o` | Out | High-speed protocol phase, including subsequent repeated STARTs. The slave tracks this even when unselected. |
| `tx_data_i[7:0]`, `tx_valid_i` | In | Source presents a byte and holds it stable until accepted |
| `tx_ready_o` | Out | A byte transfers into the engine on an edge with ready and valid high |
| `tx_done_o` | Out | Transmitted payload byte completion, with role-specific ACK behavior below |
| `rx_data_o[7:0]`, `rx_done_o` | Out | Last committed receive byte and a one-clock pulse for each update |
| `busy_o`, `frame_end_o` | Out | Active transaction or selection, and a one-clock end pulse |

Assert reset for at least one edge before use. Reset releases both lines, clears the last received byte and all events, and discards partial transfers. It can interrupt a frame without producing a legal STOP. Reset or recover the peer as needed before retrying. All parallel inputs must be synchronous to the local `clk`. All event outputs are active high for one clock.

Keep the tri-state drivers at the pad boundary as described in the [integration guide](../README.md#native-interfaces). Never feed a local drive enable back as a line level. An external target may hold SCL low after the master releases it.

### Bidirectional pin wrappers

anl_i2c_master_io and anl_i2c_slave_io replace the four separate pad signals with `scl_io` and `sda_io`, both `inout std_logic`. Each wrapper drives zero or high impedance and samples the resolved pins. Connect external pull-ups. The master wrapper exposes the four speed choices directly and omits the native custom divider ports and `C_DEFAULT_SCL_HZ`. All data handshakes and events pass through unchanged.

### Input sampling

| Generic | Default | Requirement |
| --- | ---: | --- |
| `C_CLK_FREQ` | 100,000,000 | System clock frequency in Hz, set separately for each engine |
| `C_SYNC_STAGES` | 2 | At least 2 register stages per line |
| `C_FILTER_CYCLES` | 0 | Automatic at zero. A positive value overrides the normal filter length, including Fast-mode Plus. |

The input block synchronizes both lines with matching pipelines marked `ASYNC_REG`. A change needs F consecutive samples. Normally `F = 1 + ceil(C_CLK_FREQ / 20000000)` spans at least 50 ns. During High-speed operation both engines switch to `F = 1 + ceil(C_CLK_FREQ / 100000000)` for 10 ns spike suppression. The High-speed setting always follows the clock frequency.

A change driven on a local clock edge reaches the controller after `D = C_SYNC_STAGES + F + 1` clocks with ideal pads. At 100 MHz the default D is 9 clocks in normal operation and 5 clocks in High-speed mode. Budget pad delay, pull-up rise time, sampling phase and crossing margin separately. Weak-high pull-ups in simulation are normalized to logic one.

## Master

| Generic | Default | Requirement |
| --- | ---: | --- |
| `C_DEFAULT_SCL_HZ` | 100,000 | Native master only. Select 1 through 400,000, 1,000,000 or 3,400,000 Hz, subject to the timing checks below. |
| `C_TIMEOUT_CLKS` | 2,500,000 | At least D. Maximum consecutive blocked clocks per wait. The default gives 25 ms at 100 MHz. |

| Port | Direction | Behavior |
| --- | --- | --- |
| `speed_i[1:0]` | In | Sampled on the first accepted command of a frame. See the table below. |
| `hs_code_i[2:0]` | In | Low three bits of the High-speed controller code. Defaults to `001`, giving `0x09`. Reserve `000` for diagnostics. |
| `scl_pullup_o` | Out | High enables external current-source assistance on SCL during High-speed operation. Leave open for the three lower modes. |
| `clk_per_bit_i[31:0]`, `set_scl_i` | In | Optional native divider for `00`. Pulse set high with the unsigned full SCL period in system clocks. |
| `addr_i[6:0]` | In | Unshifted target address |
| `read_i` | In | 0 writes, 1 reads |
| `count_i` | In | Natural 0 through 65,535, default 1. Zero sends only the write address, regardless of direction. |
| `stop_i` | In | Default 1 ends with STOP. Zero holds SCL low for the next command on success. |
| `cmd_valid_i`, `cmd_ready_o` | In, out | A rising edge with both high accepts one command |
| `cmd_done_o` | Out | One completion per accepted command unless reset intervenes |
| `addr_nack_o`, `data_nack_o` | Out | Target rejected the address or a write payload byte |
| `timeout_o`, `bus_error_o` | Out | Blocked progress exceeded the limit or the sampled bus conflicted with the transfer |

Keep address, direction, count and STOP stable until command acceptance. A continuously asserted valid presents another command on every ready edge. The engine takes no write data before address ACK. A byte accepted on `tx_ready_o` may still be NACKed on the bus. Only an ACKed write pulses `tx_done_o`. The master holds SCL low while waiting for a requested byte.

On a read, the master ACKs every byte except the last and pulses `rx_done_o` after each ninth clock, including the final NACK. Capture every byte. There is no native master RX backpressure or FIFO. Reserve sufficient space before issuing the read.

### Combined register read

For an example 7-bit address `0x48`, the two address bytes on the wire are `0x90` and `0x91`. The application supplies the register pointer. No device-specific commands are built into the RTL.

| Step | Address | Read | Count | STOP | Host action |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | `0x48` | 0 | 1 | 0 | Offer the command, then supply `0x0B` on the TX handshake. |
| 2 | | | | | Wait for `cmd_done_o`. On success, `busy_o` stays high and `cmd_ready_o` returns high. Stop on any fault. |
| 3 | `0x48` | 1 | 1 | 1 | Offer the next command. Capture the result on `rx_done_o` and check the final status on `frame_end_o`. |

| Phase | START | 90 | ACK | 0B | ACK | Sr | 91 | ACK | CB | NACK | STOP |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Owner | M | M | S | M | S | M | M | S | S | M | M |

Sr marks repeated START. M marks the master and S marks the slave. The test peer supplies `0xCB`. For a two-byte read use count 2 on the second command. The intermediate ACK and final NACK are automatic. A repeated START may address a different target.

![The Nexys A7 sensor ID read uses write address 0x96, pointer 0x0B and read address 0x97.](images/timing.svg)

The figure uses the board address `0x4B`. The protocol is the same as for the simulated target at `0x48` above.

### SCL timing

Set `speed_i` before command acceptance. The master holds the selection through every repeated START in the frame. The slave needs no speed input.

| `speed_i` | Package constant | Mode | Low / high clocks at 100 MHz | Ideal SCL |
| --- | --- | --- | ---: | ---: |
| `00` | `C_STANDARD` | Standard, or native configured divider | 562 / 438 | 100 kHz by default |
| `01` | `C_FAST` | Fast | 140 / 110 | 400 kHz |
| `10` | `C_FAST_PLUS` | Fast-mode Plus | 56 / 44 | 1 MHz |
| `11` | `C_HIGH_SPEED` | High-speed after entry | 20 / 10 | 3.333 MHz |

The native master uses `C_DEFAULT_SCL_HZ` when `speed_i` is omitted. A value up to 400 kHz sets the divider used by `00`. A default of 1 MHz or 3.4 MHz selects `10` or `11` and leaves the `00` divider at 100 kHz. The wrapper fixes `00` at 100 kHz.

For the first three modes `N = ceil(C_CLK_FREQ / target_hz)`, `L = ceil(N/2) + floor(N/16)` and `H = N - L`. N must be at least 4 × D. A native divider write for `00` must also be at least `ceil(C_CLK_FREQ / 400000)`. Smaller writes leave the previous setting intact. A valid write on the launch edge applies immediately to a new `00` frame. A later write affects future frames only. Other modes ignore this divider.

The counters compensate for D. With ideal pins, no stretching and prompt TX data, each ordinary bit takes N clocks. Before START the bus must remain high for L clocks. Repeated START setup takes L high clocks. START hold and STOP setup take H clocks each. Pad delay, pull-up rise time, stretching and local stalls can lengthen a transfer. For Fast-mode Plus, verify I/O drive strength, line capacitance and rise time at 1 MHz.

### High-speed mode

The sequencer implements single-master High-speed entry as described in [NXP UM10204, sections 5.3 and 6.2](https://www.nxp.com/docs/en/user-guide/UM10204.pdf). For a write followed by a read the wire sequence is as follows.

1. At 400 kHz, issue START and controller code `00001xxx`. Expect NACK.
2. At the High-speed rate, issue repeated START, address + W, ACK, data, ACK, repeated START, address + R, ACK, data, NACK and STOP.

The leading controller code is independent of the 7-bit address and byte count. It appears once per frame. Its expected NACK produces no host event. An unexpected ACK triggers STOP and `bus_error_o`. The subsequent target address follows ordinary ACK rules. The slave never acknowledges `0x08` through `0x0F` as addresses. It tracks entry even when deselected. STOP or reset clears High-speed mode. A subsequent Fast-mode Plus command observes at least the Fast-mode bus-free interval.

The controller code uses Fast timing through the low interval following its ninth bit. For the High-speed phase `U = ceil(C_CLK_FREQ / 10200000)`. Each data bit takes 2U clocks low and U clocks high. Repeated START setup and hold and STOP setup each take 2U clocks. With ideal pins, a 102 MHz system clock gives 3.4 MHz, while a 100 MHz clock gives 3.333 MHz.

**Electrical interface.** Connect `scl_pullup_o` to an appropriate switched current source on SCL. Never drive a logic one from a push-pull output. During ordinary High-speed bit transitions the output enables the current source as the master releases SCL. At a byte boundary or after repeated START it waits for SCL to read high first. The slave stretches only after an ACK. An in-byte SCL low that persists beyond the input delay and a rounded-up 40 ns rise allowance causes a bus error. The current source is off during STOP release, reset and the three lower modes.

This timing targets the 100 pF High-speed bus load class. The RTL cannot provide the physical current source, Schmitt input, slew control or pad timing. Verify those separately. The two-pin wrapper alone cannot establish High-speed electrical compliance.

**Clock checks.** High-speed entry requires a valid Fast period. U must exceed the High-speed input latency D, and the timeout must cover D. The engines check a nominal 70 ns data hold budget, using the clock frequency rounded down to whole MHz. The master budgets D clocks and the slave D + 1. Allow actual pad and routing delay in addition. If the local slave clock is too slow, the slave suppresses High-speed address ACK. An invalid master default fails at elaboration or simulation startup. An unsupported runtime selection reports `bus_error_o`, `cmd_done_o` and `frame_end_o` without issuing START.

### Completion and recovery

| Event | Behavior |
| --- | --- |
| Normal STOP | After the master observes both lines high it pulses `cmd_done_o` and `frame_end_o` and drops busy. |
| Successful hold | At the ninth falling edge of the last byte, `cmd_done_o` pulses alone. The next accepted command begins with a repeated START. |
| Address or data NACK | End the command and attempt STOP even with `stop_i = 0`. The corresponding NACK flag pulses with frame end. A final master-generated read NACK is normal. |
| Missing TX byte | After timeout the master attempts STOP, then reports timeout, command completion and frame end. |
| Missing next command | The previous command already completed. Timeout triggers STOP, `timeout_o` and `frame_end_o` without a second command completion. |
| Blocked pins | The timeout covers waiting for a free bus, SCL feedback, a stretched low, SDA release before repeated START and STOP feedback. The master releases both pins on expiry. |
| Conflict | A mismatched driven bit, including a released one sampled low, or an unexpected SCL fall during a high phase terminates the frame with `bus_error_o`. |

On faults the master reports all applicable flags with `frame_end_o` and completes any outstanding command. The timeout counter excludes programmed timing intervals and resets on progress. Pin faults can prevent a physical STOP. External recovery may be needed if the bus stays low. The core does not perform automatic bus clear, retries or multi-master arbitration.

## Slave

| Generic | Default | Behavior |
| --- | ---: | --- |
| `C_STRETCH_CLKS` | 1,000,000 | Maximum wait for each requested TX byte in local clocks. Zero disables stretching. |
| `C_STRETCH_SETUP_CLKS` | 125 | Positive setup delay after driving the first bit of a stretched byte, before releasing SCL |

| Port | Direction | Behavior |
| --- | --- | --- |
| `enable_i` | In | Default 1. Set low before START to ignore the next address. |
| `addr_i[6:0]` | In | Exact unshifted match, default `0x48`. Sampled with enable at every detected START. |
| `addr_match_o`, `read_o` | Out | Match pulse as the slave drives address ACK, and selected direction. Read stays high during a read selection. |
| `rx_ready_i` | In | Default 1. Reserve space for a byte at the detected falling edge after its eighth data bit. |
| `rx_overrun_o` | Out | A full sink refused a byte. The slave NACKs, preserves the previous RX byte and ignores further data until START or STOP. |
| `tx_nack_o` | Out | Master NACK on a transmitted byte, coincident with `tx_done_o` |
| `tx_underrun_o` | Out | A response missed its deadline. The slave transmits `0xFF` for that byte. |

A match raises busy. A following STOP or repeated START ends that selection, drops busy and pulses `frame_end_o`. Unmatched addresses produce no selection, ACK or data events. A write commits the byte on the observed ACK rising edge. A partial byte interrupted by START or STOP is discarded.

On a read the slave requests one TX byte after the falling edge of the address ACK and after each master ACK. Present valid data early for uninterrupted operation. The slave consumes exactly one byte per handshake and never requests an additional byte after a master NACK. Both ACK and NACK pulse `tx_done_o`.

If no byte is offered, the slave can hold SCL low for up to `C_STRETCH_CLKS` clocks, then it uses the fallback byte. A valid byte on the deadline wins. A stretched response also incurs the setup delay. At 100 MHz the defaults give 10 ms of wait plus 1.25 µs of setup. Allow for this delay in the master's timeout. With stretching disabled, have data ready at the first request.

For asynchronous operation, allow the slave D clocks for edge detection and one additional clock to drive the first read bit or start stretching. Add pad delay, rise time and the peer's data setup requirement within the external low phase. Choose the stretch setup count to cover SDA rise and setup at the local clock rate. The [simulation matrix](../reports/verification.md) lists tested points.

Use ordinary, unique 7-bit addresses. The controller-code range is reserved for High-speed entry. Neither engine implements 10-bit addressing, general-call semantics or SMBus packet error checking.
