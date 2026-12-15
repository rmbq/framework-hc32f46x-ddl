# Stability fixes on top of HDSC DDL 2.2.0

The driver sources in `cores/ddl/library` are the official HDSC
`hc32f460_ddl_Rev2.2.0` package. This file lists the bugs fixed in this fork,
in the drivers and in the PlatformIO glue. Most driver fixes follow what the
newer official XHSC v3 driver (`hc32_ll_*`) does. The full diffs against the
stock files are in [patches](./patches).

## Startup, linker and build

| Area | Problem | Fix |
| --- | --- | --- |
| `startup/interrupts.cpp` | Both this file and `hc32f460_interrupts.c` defined the exception handlers and `IRQ000..IRQ143_Handler` as weak symbols. With two weak definitions the linker keeps the first one it reads, so depending on link order an interrupt registered with `enIrqRegistration()` could end in `__default_handler` and hang. | The default weak aliases are only emitted for the handlers the DDL does not provide (depends on `DDL_INTERRUPTS_ENABLE`, `DDL_INTERRUPTS_SHARE_ENABLE`, `DDL_INTERRUPTS_CUSTOM_HANDLER_MANAGEMENT`). `IRQ133..135` always get the default. |
| `startup/startup.cpp` | `SCB->VTOR` was never set. An image linked behind a bootloader relied on the bootloader or the application to set it. | `Reset_Handler` sets `SCB->VTOR` to the vector table first. |
| `startup/startup.cpp` | SRAM3 wait cycles were set after `.data` / `.bss` were initialised. That is only safe at the reset clock; a bootloader may start the application at full speed. | The SRAM wait cycles (`WTCR = 0x1100`, same value as HDSC) are set before RAM is touched. |
| `ld/hc32f46x_param.ld` | `.data` used `AT (__etext)`, so the linker did not count the `.data` load image against the FLASH region. An image could run past the end of flash (for example into a settings page) without a link error. | `.data` and `.ret_ram_data` use `>RAM AT> FLASH`; `__etext` / `__etext_ret_ram` are `LOADADDR()`s. Overflow now fails the link. |
| `common/hc32f460.h`, `hc32f460_pwc.c` | The interrupt source enum had a value `INT_MAX = 511`. Including `<limits.h>` before the DDL headers broke the build (`hc32f460.h:810: error`). | Restored the official name `IINT_MAX`. |
| `common/hc32_common.h` | `MIN` / `MAX` were defined unconditionally (redefinition warnings with `<sys/param.h>` and others). | Restored the official `#if !defined()` guards. |
| `tools/platformio/platformio-build-ddl.py` | `DDL_STACK_SIZE` / `DDL_HEAP_SIZE` were added to `CPPDEFINES` as `"-D NAME=VALUE"` strings. | They are passed as proper `(name, value)` defines. |

## Drivers

| Driver | Problem | Fix |
| --- | --- | --- |
| USART | `USART_SendData()` wrote `DR_f.TDR`, a 32-bit read-modify-write of `DR`. The read also reads `RDR`, which clears RXNE: a received byte the RX interrupt had not fetched yet was lost. | Write the 16-bit TDR half only (`strh`, no read). |
| USART | UART baud rate: float32 math, fraction truncated. | Integer math with rounding (as v3). Never worse than before; worst case error in a test of 156 clock/baud combinations went from 0.51% to 0.38%. |
| SPI | `SPI_ClearFlag()` cleared a write-0-to-clear flag through the `SR_f` bitfield (read-modify-write): a flag set between the read and the write was lost. | Single write of `SR` with only the requested bit 0 (as v3). |
| I2C | After a NACK on the address, `NACKF` stayed set, so the next `I2C_TransData()` stopped after one byte and returned `Ok`. | Clear `NACKF` on the NACK paths of `I2C_TransAddr()` / `I2C_Trans10BitAddr()`. |
| I2C | `I2C_TransData()` returned `Ok` when the slave NACKed a byte before the last one. | Returns `Error` in that case (a NACK on the last byte is still normal). |
| EFM | Busy-wait loops set `ErrorTimeout` after 0x1000 iterations but kept waiting: a sector erase (milliseconds) returned `ErrorTimeout` although it succeeded, and a stuck flash hung forever. | Loops leave on timeout; limits sized for program / sector erase / mass erase at 200 MHz. |
| EFM | `EFM_SequenceProgram()` left sequence program mode without waiting for the tail word (length not a multiple of 4). | Waits for `OPTEND` of the tail word; stops after a timeout. |
| SRAM | `SRAM_Init()` OR-ed the wait cycles into `WTCR`, so a field already set (by the startup) gave wrong cycles. | Replaces the fields. |
| SRAM | With SRAM3 in `u8SramIdx`, the parity setting for the other SRAMs was skipped. | ECC (SRAM3) and parity (others) are configured independently. |
| SRAM | `SRAM_ClrStatus()` used `CKSR |=` on a write-1-to-clear register, clearing every pending flag. | Plain write. |
| CLK | The settle waits after a system clock switch and after restoring the clock gates (vendor note: 30 us) were about 10..15 us at 200 MHz. | Wait count raised from 0x200 to 0x1000. |
| DMA | `DMA_Set*()` readback loops never left on timeout (infinite loop, for example with the DMA clock gated). | `break` on timeout. |
| DMA | `DMA_DeInit()` wrote the global `RCFGCTL` through the per-channel macro (ch > 0 hit other registers), and reset the channel before disabling it. | Disable first, no `RCFGCTL` write, clear the channel's interrupt mask and flags (as v3). |
| DMA | `DMA_ClearIrqFlag()` used `INTCLRx |=`. | Plain write (write-1-to-clear). |
| Interrupts | `IRQ129_Handler` tested DMA1 flags for the DMA2 block-transfer-complete callbacks (ch1..3). | Uses the DMA2 flags. |
| Interrupts | No `__DSB()` after the callback in the `IRQ000..127` wrappers (Arm erratum 838869: the interrupt can re-enter after a flag-clearing store at the end of the ISR). | `__DSB()` after each callback (as v3). |
| EXINT / NMI | `EICFR |=` / `NMICFR |=` on write-1-to-clear registers. | Plain writes. |
| NMI | `NMI_IrqHandler()` called a NULL callback when NMI was enabled without `NMI_Init()`; `NMI_DeInit()` wrote the read-only `NMIFR`. | NULL check (flags are cleared instead); `NMI_DeInit()` clears through `NMICFR`. |
| Timer A | `TIMERA_DeInit()` reset the shared `AOS` hardware trigger selection of all Timer A units. | Not touched any more (as v3). |
| Timer A | `TIMERA_CompareInit()` on an odd channel wrote its cache value into the next channel's compare register even with the cache disabled. | Only written when the cache is enabled. |
| ADC | `ADC_PollingSa()` did not clear a stale `EOCAF` before starting, and left the ADC running after a timeout: the next call could return stale data at once. | Clears `EOCAF` before start (single write), stops the conversion on timeout. |
| Utility | `Ddl_Delay1us()` at <= 10 MHz used a non-volatile counter that the compiler removes. | Volatile counter. |

## Known limitations not changed

- `PORT_Init()` enables the output before the output level is set: call
  `PORT_SetBits()` / `PORT_ResetBits()` (or `PORT_SetPortData()`) before
  `PORT_Init()` for pins that must not glitch.
- Many status-flag clear functions in Timer0 / Timer4 / Timer6 / SWDT / WDT
  still use bitfield read-modify-writes. Do not clear flags of the same unit
  from an ISR and from the main loop.
- `I2C_ReceiveData()` with one byte relies on a prior
  `I2C_AckConfig(..., I2c_NACK)`; there is no bus-busy recovery.
- `Ddl_Delay1ms()` / `Ddl_Delay1us()` assume 10 cycles per loop iteration and
  `SystemCoreClock`; they are not exact.
- `board_build.ddl.usbfs` does not build: the USB library is not part of this
  package.
- The default stack is 1 KB (`board_build.stack_size` to change it).
