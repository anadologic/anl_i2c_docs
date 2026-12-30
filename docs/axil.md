# AXI4-Lite I²C programming guide

The commercial package's MicroBlaze example includes a C driver and interrupt-driven firmware. The Nexys A7 onboard ADT7420 uses address `0x4B`. The standalone simulation example below uses `0x48`.

anl_i2c_master_axil initiates transfers. anl_i2c_slave_axil responds to one programmed 7-bit address. Both present a 32-bit AXI4-Lite slave interface, independent byte FIFOs and an active-high level interrupt `irq_o`. Each instance runs entirely on its own `s_axi_aclk`.

## Integration

Compile the [native dependencies](../README.md#integration), FIFO and register block before the selected peripheral. Assert synchronous `s_axi_aresetn` low for at least one rising edge. Reset releases both lines, disables the peripheral, empties both queues, clears sticky events and cancels outstanding AXI transactions. It can interrupt a transfer without a STOP.

| Generic | Default | Meaning |
| --- | ---: | --- |
| `C_CLK_FREQ` | 100,000,000 | Local AXI clock frequency in Hz |
| `C_SYNC_STAGES` | 2 | At least two SCL and SDA synchronizer stages |
| `C_FILTER_CYCLES` | 0 | Automatic filter, or a positive normal-mode sample count |
| `C_TX_FIFO_DEPTH`, `C_RX_FIFO_DEPTH` | 16 each | Independently 1–65,535 bytes |
| `C_S_AXI_ADDR_WIDTH` | 6 | Local byte address width, 6–32 |
| `C_S_AXI_DATA_WIDTH` | 32 | 32 only |
| `C_DEFAULT_SCL_HZ` | 100,000 | Master reset selection, one of 100,000, 400,000, 1,000,000 or 3,400,000 Hz |
| `C_TIMEOUT_CLKS` | 2,500,000 | Master blocked-clock limit, including waits for TX or the next command |
| `C_STRETCH_CLKS` | 1,000,000 | Slave wait for a missing TX byte. Zero disables stretching. |
| `C_STRETCH_SETUP_CLKS` | 125 | Slave data setup clocks before releasing a stretched SCL |

Connect `scl_i` and `sda_i` to the actual pad levels. Each active-high `scl_oe_o` or `sda_oe_o` pulls the corresponding pin low. Use [open-drain drivers](../README.md#native-interfaces) and external pull-ups. Both instances expose `hs_active_o`. The master also exposes `scl_pullup_o` for an external High-speed SCL current source. Leave that output open for slower modes. The [native timing and electrical limits](native.md#high-speed-mode) apply.

## Vivado IP Catalog

The customer package includes both peripherals in its `ip/` folder as `anadologic.com:ip:anl_i2c_master_axil:1.0` and `anadologic.com:ip:anl_i2c_slave_axil:1.0`. Add that folder as an IP repository in Vivado. The configuration dialogs set the generics above, except the address and data widths, which are fixed at 12 and 32 bits. `C_CLK_FREQ` does not follow the connected clock, so enter the actual `s_axi_aclk` rate. The packages contain no I/O buffers, so connect open-drain drivers as described above. Accesses in the 4 KiB page beyond the register map return `SLVERR`.

## Register map

Offsets are word-aligned byte offsets from the peripheral base. Reset values assume default generics and an idle bus. Reserved fields read as zero and ignore writes.

| Offset | Register | Access | Reset | Fields |
| --- | --- | --- | --- | --- |
| `0x00` | CONTROL | RW | Master `0x10`, slave `0` | Bit 0 enable. Master bits 2:1 speed, 6:4 High-speed controller code suffix |
| `0x04` | STATUS | RO | `0x05` | Live queue and engine flags |
| `0x08` | TRANSFER | RW | Master `0x00010048`, slave `0x48` | Bits 6:0 unshifted address. Master bit 7 read, 8 hold, 31:16 byte count |
| `0x0C` | TX_DATA | WO | — | Enqueue bits 7:0 |
| `0x10` | RX_DATA | RO | `0` | Bit 31 valid, bits 7:0 oldest byte. A valid read pops one byte. An empty read returns zero. |
| `0x14` | FIFO_LEVEL | RO | `0` | Bits 31:16 TX count, 15:0 RX count |
| `0x18` | FIFO_THRESHOLD | RW | `0x00080001` | Bits 31:16 TX low watermark, 15:0 RX high watermark |
| `0x1C` | FIFO_COMMAND | WO | — | Bit 0 flush TX, 1 flush RX |
| `0x20` | IRQ_ENABLE | RW | `0` | Bits 7:0 interrupt mask |
| `0x24` | IRQ_STATUS | RO | `0x02` | Raw levels and sticky events |
| `0x28` | IRQ_CLEAR | WO | — | Write ones to clear sticky events |
| `0x2C` | IRQ_PENDING | RO | `0` | IRQ_STATUS AND IRQ_ENABLE |
| `0x30` | COMMAND | WO | — | Master only. Write bit 0 high to launch TRANSFER once. |

| STATUS bit | Meaning |
| --- | --- |
| 0, 1 | TX empty, TX full |
| 2, 3 | RX empty, RX full |
| 4 | Master busy, including a held bus, or slave selected |
| 5 | Native engine requesting the next outgoing byte |
| 6 | Master enabled and ready for a command. Check RX space separately for reads. |
| 7 | High-speed phase active |
| 8 | Selected slave is responding to a read |

### Master commands

Set CONTROL bit 0 and choose bits 2:1. Values `00`, `01`, `10` and `11` select Standard, Fast, Fast-mode Plus and High-speed respectively. With the default controller code these enabled CONTROL words are `0x11`, `0x13`, `0x15` and `0x17`. The default High-speed preamble byte is `0x09`. Reserve suffix `000` for diagnostics. A speed that exceeds the native engine's sampling limits reports a bus error on launch.

Program TRANSFER before writing COMMAND. The engine samples the address, direction, count and hold flag when the launch write commits. Software may then prepare the next transfer. A successful AXI write acknowledges command acceptance. Poll IRQ_STATUS or use an interrupt to determine the I²C result.

- **Write.** Preload TX_DATA or keep it supplied during the transfer. A write may exceed the TX FIFO depth. The engine waits with SCL low for missing bytes, subject to `C_TIMEOUT_CLKS`. Address NACK preserves all queued bytes. A data byte has already left the FIFO when it is NACKed. Check FIFO_LEVEL and flush stale bytes before retrying.
- **Read.** The entire count must fit in the free RX space at launch. The native receiver cannot stall. The check includes an arriving byte from a held command and space freed by a coincident RX_DATA read. The engine NACKs the last byte. A received zero reads as `0x80000000`.
- **Probe.** Count zero always sends a write address with no payload, even with bit 7 set.
- **Repeated START.** Set hold to suppress STOP on success. At command completion, STATUS bits 4 and 6 are both high while enabled. Launch the next command before the hold timeout. It starts with a repeated START and retains the original frame speed. Clear hold on the last command. A hold timeout ends the frame without a second command-done event.
- **Disable.** Clearing enable blocks new commands. An active command continues. A held bus needs a follow-up command after re-enabling or the native timeout to end the frame.

### Slave behavior

The slave samples enable and its address at each START, including repeated START. Changing either during an active selection affects the next selection. Preload responses in TX_DATA. An empty transmitter stretches SCL while waiting for software, then sends `0xFF` and sets the underrun flag if the wait expires. A controller's final NACK ends transmission without consuming the next queued byte. A full receiver NACKs a new byte and preserves the existing data.

## Interrupts

`irq_o` is high whenever IRQ_PENDING is nonzero. IRQ_STATUS captures events even while masked. Bits 0 and 1 are live levels. Bits 2–7 remain set until cleared or reset. A simultaneous hardware event wins over a clear. Repeated events can coalesce.

| Bit | Mask | Master | Slave |
| --- | --- | --- | --- |
| 0 | `0x01` | RX count at or above threshold | Same |
| 1 | `0x02` | TX count at or below threshold | Same |
| 2 | `0x04` | Frame ended, including faults | Selection ended at STOP or repeated START |
| 3 | `0x08` | Command done, including failed commands | RX overrun |
| 4 | `0x10` | Address NACK | Address match |
| 5 | `0x20` | Data NACK | Controller NACK, normal at the end of a read |
| 6 | `0x40` | Timeout | TX underrun |
| 7 | `0x80` | Bus error | Byte transmitted, including fallback bytes |

The TX watermark is 0 through TX depth minus one and defaults to half the depth rounded down. The RX watermark is 1 through RX depth and defaults to one. To remove a live interrupt, drain RX, replenish TX or mask its source. Write only the observed sticky bits to IRQ_CLEAR and recheck pending events before returning.

## Combined register read

The master bench exercises this Fast-mode example against a simulated device at `0x48`. Start with empty queues and an idle master. Bound every polling loop and handle AXI errors.

1. Write `0x13` to CONTROL and `0xFC` to IRQ_ENABLE. Clear stale sticky events with `0xFC` at IRQ_CLEAR.
2. Write the register pointer `0x0B` to TX_DATA. Write `0x00010148` to TRANSFER for a one-byte write with hold, then `1` to COMMAND.
3. Wait for IRQ_PENDING. Treat any `0xF0` bit as a failure. Expect `0x08` for command done with the bus held. Clear that bit.
4. Write `0x000100C8` to TRANSFER for a one-byte read with STOP, then `1` to COMMAND. The master issues a repeated START.
5. Wait for IRQ_PENDING, check for errors and expect `0x0C` for command done and frame end. Clear those bits. The modeled reply `0xCB` reads as `0x800000CB` from RX_DATA.

## AXI4-Lite transaction rules

AW and W may arrive in either order or together. The write commits once on the clock after both have been captured. One read and one write may be outstanding independently. Both PROT fields are ignored. RDATA, RRESP and BRESP remain stable while stalled.

AR captures the pre-update value. RX_DATA pops at that handshake, even if RREADY is delayed. Reading an empty queue on an arrival returns empty and leaves the new byte queued. A full FIFO can accept a replacement on the same edge as a pop. A flush overrides queue updates on its edge and may discard an arriving byte. It leaves the wire engine and sticky events running. Flush idle queues for predictable recovery.

WSTRB selects byte lanes. Low-byte operations require lane 0. Threshold validation uses the merged word and rejects the entire write on error. A zero-strobe write to a writable address has no effect.

Successful transactions return `OKAY`. Unaligned or unmapped addresses, invalid access directions, slave accesses to COMMAND, invalid threshold pairs and a push to a full TX FIFO without a simultaneous pop return `SLVERR`. So does a launch when disabled, when the master cannot accept a command or when a read would exceed available RX capacity. Rejected launches have no wire side effect. Failed reads return zero.
