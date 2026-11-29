# External QSPI Flash & Partition Map

The external 16 MB QSPI NOR Flash is mapped to `0x60000000–0x60FFFFFF` via `FLEXSPI1`. Standard DFU updates (`cmd = 4`) write the unpacked `BINA` stream (`raw_firmware.bin`, `0x00E9E000` bytes) sequentially starting at **`0x60040000`**.

---

## 1. Full 16 MB QSPI Flash Layout

| QSPI Address | `raw_firmware` Offset | Used Span / Size | Region / Contents |
| :--- | :--- | :--- | :--- |
| `0x60000000 – 0x6000FFFF` | *(not in DFU)* | 64 KB | Stage-0 Bootloader (NXP FCB, IVT, boot selector) — untouched by DFU |
| `0x60010000 – 0x6003DFFF` | *(not in DFU)* | 184 KB | Hardware ID / factory config (`BOOT JME=1/2/3`, calibration); writable via `cmd = 2` |
| `0x6003E000 – 0x6003FFFF` | *(from Packet 0)* | 8 KB (4 KB sector) | Stored firmware version string (`"V1.1.0.x\0"`) |
| `0x60040000 – 0x6007FFFF` | `0x000000 – 0x03FFFF` | **219.3 KB** / 256 KB | **`master` firmware** (`0x000000..0x036D07`, **36.7 KB free**) |
| `0x60080000 – 0x600BFFFF` | `0x040000 – 0x07FFFF` | **188.3 KB** / 256 KB | **`jme3` firmware** (`0x040000..0x06F162`, **67.7 KB free**) |
| `0x600C0000 – 0x600FFFFF` | `0x080000 – 0x0BFFFF` | 240 KB / 256 KB | DSP floating-point lookup tables (`0x080000..0x086000`, `0x08A000..0x0C0000`) |
| `0x60100000 – 0x6013FFFF` | `0x0C0000 – 0x0FFFFF` | 0 / 256 KB | Unused (zero-filled) |
| `0x60140000 – 0x60143FFF` | `0x100000 – 0x103FFF` | 16 KB | Factory Preset Bank A (`BIackface CL`, `British Class`, `Boutique Amp`, `Boutique Bass`…) |
| `0x60148000 – 0x6014BFFF` | `0x108000 – 0x10BFFF` | 16 KB | Factory Preset Bank B (second copy / sibling hardware preset bank) |
| `0x60180000 – 0x6018FFFF` | `0x140000 – 0x14FFFF` | **62.8 KB** / 64 KB | **`m_dfu` DFU bootloader** (`0x140000..0x14FB57`) — **DO NOT CORRUPT** |
| `0x601C0000 – 0x601FBFFF` | `0x180000 – 0x1BBFFF` | 240 KB | DSP coefficients / tables (`float32`) |
| `0x60240000 – 0x60250FFF` | `0x200000 – 0x210FFF` | 68 KB | Drum machine rhythm/MIDI patterns (`001 POP 44 120`, `001 LATIN 44 120`…) |
| `0x60260000 – 0x604CCFFF` | `0x220000 – 0x48CFFF` | 2,484 KB (~2.4 MB) | Drum machine audio sample bank (`BankV2.0`, 16-bit PCM samples) |
| `0x604D0000 – 0x6063FFFF` | `0x490000 – 0x5FFFFF` | 0 / 1,472 KB | Unused (zero-filled) |
| `0x60640000 – 0x60656FFF` | `0x600000 – 0x616FFF` | 64 KB | UI Asset Bank 1: Offset table (`0x600000`) + indexed/RLE RGB565 sprites/fonts (`0x608000`) |
| `0x60680000 – 0x60689FFF` | `0x640000 – 0x649FFF` | 12 KB | UI Asset Bank 2: Offset table (`0x640000`) + RLE RGB565 graphics (`0x648000`) |
| `0x606C0000 – 0x60AB8FFF` | `0x680000 – 0xA78FFF` | 4,044 KB (~4.0 MB) | UI Asset Bank 3: Offset table (`0x680000`) + RLE RGB565 icons/screens (`0x688000`) |
| `0x60AC0000 – 0x60C3FFFF` | `0xA80000 – 0xBFFFFF` | 0 / 1,536 KB | Unused (zero-filled) |
| `0x60C40000 – 0x60E1FFFF` | `0xC00000 – 0xDDFFFF` | 1,920 KB (~1.9 MB) | Factory cabinet IRs / neural amp models (IEEE-754 `float32`) |
| `0x60E40000 – 0x60E5DFFF` | `0xE00000 – 0xE1DFFF` | 120 KB | User IR slots (default placeholder `"--------"`) |
| `0x60EC0000 – 0x60EDDFFF` | `0xE80000 – 0xE9DFFF` | 116 KB | User Amp slots (default `"USER AMP 01"`, `"USER AMP 02"`, …) |
| `0x60EE0000 – 0x60FFFFFF` | *(not in DFU)* | ~1.1 MB | Persistent user presets & system settings (preserved across firmware updates) |

---

## 2. Executable Firmware Images

All three executable images are linked to run from **ITCM at `0x00000000`** (copied from QSPI flash into ITCM by the Stage-0 bootloader before jumping to `Reset_Handler`).

| Image | `raw_firmware` Offset | QSPI Flash Base | Used Size | Free Slot Space | Initial SP | `Reset_Handler` | `NMI_Handler` | `HardFault` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`master`** | `0x000000` | `0x60040000` | `0x36D08` (219.3 KB) | `0x92F8` (**36.7 KB**) | `0x2003B000` | `0x00030619` | `0x00009DD3` | `0x00009FBF` |
| **`jme3`** | `0x040000` | `0x60080000` | `0x2F163` (188.3 KB) | `0x10E9D` (**67.7 KB**) | `0x2003B000` | `0x00028B01` | `0x00003F5B` | `0x00005D33` |
| **`m_dfu`** | `0x140000` | `0x60180000` | `0x0FB58` (62.8 KB) | `0x04A8` (1.2 KB) | `0x20020000` | `0x0000F2BD` | `0x0000E7C7` | `0x0000EB4F` |

### Notes on `master` vs `jme3`
* Both images contain `"BOOT JME=1"`, `"BOOT JME=2"`, `"BOOT JME=3"` and `"Soran Dual Stomp"` (inside IAR-compressed `.data`), as well as nearly identical peripheral drivers.
* `master` is ~31 KB larger than `jme3` and has significantly more GPIO1/GPIO2 references, strongly suggesting `master` targets **Dual Stomp / Dual Stomp Lite** while `jme3` targets **Tiny Stomp** (fewer physical controls/footswitches). Confirm exact selection logic by checking `BOOT JME=` cross-references in Ghidra.
