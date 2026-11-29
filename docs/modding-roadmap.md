# Modding & Recompilation Roadmap

Because the Soran Dual Stomp firmware is **unencrypted and unsigned**, and runs on a well-documented **NXP i.MX RT106x (Cortex-M7)** using the standard **MCUXpresso SDK**, it is an unusually friendly target for customization.

Recompiling the entire stock firmware from decompiled C is unnecessary unless you plan to replace the entire OS. Choose the path below that matches your goals.

---

## Step 0: Safety & Repeatable Build Pipeline (Required First)

1. **Build a `NUX DFU\x02` Unpacker / Repacker Tool (`tools/nux_dfu.py`):**
   * **Unpack:** Parse `JME-EN_V1.1.1_modified.bin`, verify header/packet sequence numbers, strip the 28-byte packet headers, and output `raw_firmware.bin` plus split images (`master.bin`, `jme3.bin`, `m_dfu.bin`, assets).
   * **Repack:** Re-slice a modified `raw_firmware.bin` into 29,937 packets (`cmd=1` Packet 0 with `~("AE-100X")` + version + size, `cmd=4` Packets 1..29,936 with progress `1..100` and `seq = 0..0x74EE, 0xFFFFFFFF`), rebuild the `NUX DFU\x02` header (`VID=0x9527`, `PID=0xC157`, `BINA`/`TEXT`/`EXTR` directory), and verify a **bit-for-bit round-trip match** against the stock `.bin` before making any changes.
2. **Enforce DFU Brick Protection:**
   * Have the repacker **refuse to modify `0x00140000–0x0014FFFF` (`m_dfu`)** by default (or verify its SHA-256 matches stock).
   * As long as Stage-0 (`0x60000000`, untouched by DFU) and `m_dfu` (`0x60180000`) remain intact, holding both footswitches on power-up will always recover the pedal over USB.
   * *(Optional hardware safety net)* Open the enclosure once to check for exposed **SWD (`SWDIO`/`SWCLK`/`RESET`/`GND`)** pads and NXP **Serial Download Mode (`BOOT_MODE`)** pins before flashing experimental code.

---

## Path A: Asset & Data Modding *(Fastest — No C Compilation)*

Best for customizing **factory presets, UI splash screens/icons/fonts, drum samples/patterns, or built-in IRs/amp tables**:

1. Reverse-engineer the target asset format in Python:
   * **UI Graphics (`0x600000`, `0x640000`, `0x680000`):** Offset tables pointing to headered, palette-indexed RGB565 RLE bitmaps.
   * **Drum Patterns & Samples (`0x200000`, `0x220000`):** Pattern metadata + `BankV2.0` 16-bit PCM sample bank.
   * **Factory Presets (`0x100000`, `0x108000`) & Factory IRs (`0xC00000`):** Fixed-stride preset structs and `float32` impulse responses.
2. Write Python export/import scripts to edit assets cleanly.
3. Repack with `nux_dfu.py` and flash via the official `Device Firmware Updater`.

---

## Path B: Hybrid Modding — C Code Caves + Binary Hooking *(Recommended for Firmware Mods)*

Best for **adding/modifying DSP effects, changing footswitch/MIDI/expression behavior, tweaking UI screens, or unlocking parameters** while keeping 100% of the stock amp modeling, USB Audio/ASIO, and hardware initialization working out of the box.

### Why This Works So Well Here
* `master.bin` uses `219.3 KB` of its `256 KB` ITCM slot, leaving **36.7 KB (`0x00037000–0x0003FFFF`) of zero-wait-state executable RAM** immediately available inside the existing binary! (`jme3.bin` has **67.7 KB** free at `0x0002F200–0x0003FFFF`.)
* Larger C/DSP modules or lookup tables can also be placed in the **~3 MB of zero-filled QSPI flash** (`0x604D0000–0x6063FFFF`, `0x60AC0000–0x60C3FFFF`) or copied into external SDRAM (`0x80000000+`).

### Workflow
1. **Reverse engineer key hook points in Ghidra** (see setup below):
   * Audio `SAI` + `eDMA` callback / main DSP block processing loop.
   * Effect slot dispatch table & parameter structures.
   * Footswitch / encoder / ADC input scan loop and MIDI parser (`OK=MIDI`).
   * Display / UI draw primitives.
2. **Write your mods in standard C/C++** and compile with **`arm-none-eabi-gcc`**:
   ```bash
   arm-none-eabi-gcc -mcpu=cortex-m7 -mthumb -mfpu=fpv5-d16 -mfloat-abi=hard \
     -Os -ffunction-sections -fdata-sections ...
   ```
3. **Link into the free ITCM region (`0x00037000`):**
   * Provide a `symbols.ld` linker script declaring addresses of stock helper functions and globals discovered in Ghidra (e.g., `PROVIDE(dsp_process_block = 0x0001xxxx | 1);`).
   * Link your compiled `.o` files to `ORIGIN = 0x00037000, LENGTH = 0x9000` (with `.bss`/state placed in an unused DTCM/OCRAM/SDRAM slice).
4. **Patch minimal Thumb-2 `BL` / trampoline hooks** into `master.bin` (automated via a Python patcher script), repack into `NUX DFU\x02`, and flash.

---

## Path C: Full Clean-Room Firmware Recompile *(Complete Replacement)*

Only recommended if you want to build a **brand-new open-source pedal OS / DSP engine** from scratch (replacing all stock effects and UI).

### Workflow
1. **Extract the Board Support Package (BSP) from `master.bin` in Ghidra:**
   * Clock tree (`CCM` / `CCM_ANALOG` PLL frequencies).
   * Pin muxing (`IOMUXC` pad mux & config registers).
   * Audio codec init (`LPI2C` or `LPSPI` register writes + `SAI1–3` / `eDMA` format).
   * External SDRAM timings (`SEMC` init struct).
   * Display controller init (`LPSPI` commands, resolution, orientation).
   * Footswitches, LEDs, rotary encoders, pots (`GPIO`, `ADC`/`ADC_ETC`), and TRS/USB MIDI.
2. **Build with NXP MCUXpresso SDK for MIMXRT1060 + `arm-none-eabi-gcc` + CMake:**
   * Configure the linker script so the vector table and `.text` reside at **`0x00000000`** (ITCM, max 256 KB — or use FlexSPI XIP at `0x60040000` if larger) and stack/data in **DTCM (`0x20000000`)**.
   * Package the compiled `.bin` into the `master` slot (`0x000000`) of a `NUX DFU\x02` container while keeping `m_dfu` (`0x140000`) intact.

---

## Ghidra Setup Checklist (`master.bin`)

When importing the extracted `master.bin` (`raw_firmware.bin[0x000000:0x040000]`) into Ghidra:

1. **Processor / Language:** `ARM:LE:32:Cortex` (Cortex-M7, Thumb-2).
2. **Base Address:** `0x00000000` (ITCM).
3. **Add Memory Blocks:**
   * `ITCM`: `0x00000000`, length `0x040000` (RWX, loaded from `master.bin`)
   * `DTCM`: `0x20000000`, length `0x040000` (RW, uninitialized)
   * `OCRAM`: `0x20200000`, length `0x080000` (RW, uninitialized)
   * `FLEXSPI_FLASH`: `0x60040000`, length `0x0E9E000` (R, optionally overlaid with `raw_firmware.bin` so flash asset pointers resolve!)
   * `SDRAM`: `0x80000000`, length `0x02000000` (RW, uninitialized — adjust once exact SDRAM size is confirmed from `SEMC` init)
4. **Load SVD:** Import NXP's official **`MIMXRT1062.svd`** (using the Ghidra SVDLoader script/plugin) to automatically label all peripheral registers (`0x40000000–0x4200FFFF`).
5. **Decompress `.data` (Optional but Very Helpful):** `master`'s initialized globals (including USB descriptors, effect names, and tables) are compressed by IAR and unpacked into DTCM at boot by `__iar_data_init3` (`0x00030640`). Emulating or running a small Python/Unicorn script over `Reset_Handler` -> `__iar_data_init3` populates DTCM (`0x20000000`) so all initialized structs and strings become visible in Ghidra!
