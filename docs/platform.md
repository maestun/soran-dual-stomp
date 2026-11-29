# Platform & Hardware Architecture

## 1. MCU / SoC Identification

The Soran Dual Stomp runs on an **NXP i.MX RT106x** crossover MCU (**ARM Cortex-M7**, Thumb-2, hardware FPU, 160 external IRQs) — specifically **MIMXRT1061** or **MIMXRT1062**.

### Supporting Binary Evidence

1. **RT106x-Exclusive Peripheral Base Addresses:**
   * `s_gpioBases` (observed in `master` @ `0x0002F41C`, `jme3` @ `0x00067930`, and `m_dfu` @ `0x0014F294`) enumerates **GPIO1–GPIO9**, including the high-speed **GPIO6–GPIO9** registers (`0x42000000`, `0x42004000`, `0x42008000`, `0x4200C000`). These fast GPIO ports exist on the i.MX RT106x family and are absent on RT105x and RT102x.
   * `s_flexspiBases` includes both **FLEXSPI1** (`0x402A8000`) and **FLEXSPI2** (`0x402A4000`), another RT106x family trait.
2. **Vector Table:**
   * All three firmware images (`master`, `jme3`, `m_dfu`) carry Cortex-M7 vector tables covering **IRQ0–IRQ159** (160 IRQs / 176 total 32-bit vectors = `0x2C0` bytes), matching the MIMXRT106x interrupt table.
3. **Why MIMXRT1061 / MIMXRT1062 (and not MIMXRT1064):**
   * The firmware boots and reads assets from **FlexSPI1** (`0x60000000`, external 16 MB QSPI NOR Flash). All `0x70000000` occurrences inspected in `master` and `jme3` are parts of IEEE-754 double-precision float constants (e.g. `0xBFEA8FF970000000`), not FlexSPI2 internal-flash XIP addresses.
   * Neither `LCDIF` (`0x402B8000`), `PXP` (`0x402B4000`), nor `CSI` (`0x402BC000`) are referenced by any firmware image, indicating the color TFT display is driven via **LPSPI** rather than parallel RGB. Both MIMXRT1061 (no LCDIF) and MIMXRT1062 (with unused LCDIF) remain candidates until confirmed via PCB inspection or `OCOTP` / `USB_ANALOG_DIGPROG` reads.

---

## 2. Memory Architecture

| Memory Region | Base Address | Bus / Controller | Observed Usage |
| :--- | :--- | :--- | :--- |
| **ITCM** | `0x00000000` | Cortex-M7 TCM | Active firmware execution (`master`, `jme3`, or `m_dfu` copied from flash at boot; 256 KB slot) |
| **DTCM** | `0x20000000` | Cortex-M7 TCM | Stack (`SP = 0x2003B000` in `master`/`jme3`, `0x20020000` in `m_dfu`), `.data`, `.bss`, DSP state |
| **OCRAM** | `0x20200000` | On-chip SRAM | DMA buffers / shared runtime buffers (references observed up to `0x20240000+`) |
| **QSPI NOR Flash (16 MB)** | `0x60000000` | `FLEXSPI1` (`0x402A8000`) | Bootloader, firmware images, presets, drum bank, UI graphics, cabinet IRs (`SpiNorFalshGeneric`) |
| **External SDRAM** | `0x80000000` | `SEMC` (`0x402F0000`) | Large audio buffers (delay lines, reverb, looper, drum playback) |

---

## 3. Peripheral Inventory

The firmware retains NXP MCUXpresso SDK assertion strings (including source paths), confirming the active peripheral drivers:

| Peripheral | Driver File (`Y:\Studio\GIO\JME\JME\...`) | Role / Notes |
| :--- | :--- | :--- |
| **SAI1 / SAI2 / SAI3** | `drivers\fsl_sai.c` | Audio codec I2S/TDM interfaces (`0x40384000` 4-ch, `0x40388000` 1-ch, `0x4038C000` 1-ch) |
| **eDMA0** | `drivers\fsl_edma.c` | Low-latency audio & peripheral DMA transfers (`0x400E8000`) |
| **FlexSPI1** | `drivers\fsl_flexspi.c` | 16 MB external QSPI NOR Flash (`0x402A8000`, `SpiNorFalshGeneric`) |
| **SEMC** | `drivers\fsl_semc.c` | External SDRAM controller (`0x402F0000`) |
| **LPSPI1–4** | `drivers\fsl_lpspi.c` | SPI peripherals (`s_lpspiHandle[1..4]` — likely TFT LCD, shift registers, or codec control) |
| **LPUART1–8** | `drivers\fsl_lpuart.c` | Serial I/O (TRS MIDI / debug logging / inter-module comms; strings `OK=AT`, `OK=MIDI`) |
| **GPIO1–9** | `drivers\fsl_gpio.c` | Footswitches, encoders, LEDs, hardware ID strapping |
| **ADC / ADC_ETC / XBARA1** | `drivers\fsl_adc.c`, `fsl_adc_etc.c`, `fsl_xbara.c` | Knobs / expression pedal / analog sensing |
| **PIT** | `drivers\fsl_pit.c`, `fsl_pit.h` | Periodic timers (UI tick, metronome `user\drum\metro.c`) |
| **USB OTG1 / OTG2** | `usb\osa\fsl_os_abstraction_bm.c` | USB 2.0 High-Speed Audio (Core Audio / Soran ASIO V6.14.0), USB MIDI, USB Host (added in V1.1.1), and DFU |
| **CCM / CCM_ANALOG / DCDC** | `drivers\fsl_clock.c`, `fsl_clock.h` | System & audio PLL clocks, power management |

---

## 4. Software Stack, Toolchain & OEM Lineage

* **OS Model:** **Bare-metal** (`fsl_os_abstraction_bm.c` — no FreeRTOS/Zephyr).
* **Compiler:** **IAR Embedded Workbench for ARM**
  * Confirmed by build paths (`Y:\Studio\GIO\JME\JME\{master,jme3,m_dfu}\iar\..\drivers\fsl_pit.h`) and IAR's `__iar_data_init3` LZ/packbits `.data` decompression routine at `master` startup (`0x00030640`).
* **OEM Lineage:**
  * Shares its DFU container (`NUX DFU\x02`), USB DFU identifiers (`VID 0x9527` / `PID 0xC157`), and internal branding strings (`NUXPEDAL20201210`, `AE-100X`, `AE-100 DFU`, `JME STOMPBOX DFU`) with the **Cherub Technology / NUX** multi-effects platform.
  * Three hardware targets share one firmware package (`BOOT JME=1`, `BOOT JME=2`, `BOOT JME=3`), matching the release notes for **Soran Dual Stomp**, **Dual Stomp Lite**, and **Tiny Stomp**.

---

## 5. Open Hardware Questions (To Confirm via Ghidra / PCB Inspection)

* Exact RT106x part number (`MIMXRT1061` vs `MIMXRT1062`) and CPU clock frequency (528 MHz vs 600 MHz).
* Exact external SDRAM part & capacity (e.g., 16 MB vs 32 MB) from `SEMC` init parameters.
* Exact audio ADC/DAC/codec IC(s) and sample rate (likely 48 kHz or 44.1 kHz, 24/32-bit over `SAI`).
* Exact TFT LCD controller (e.g., ST7789 / ILI9341 over `LPSPI`) and resolution.
* Pinout mapping for footswitches, rotary encoders, pots (`ADC`), LEDs, UART/MIDI, and PCB SWD test pads.
