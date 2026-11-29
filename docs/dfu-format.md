# `NUX DFU\x02` Container Format & Flashing Protocol

## 1. File Container Layout (`JME-EN_V1.1.1_modified.bin`)

Total file size: `16,168,609` bytes (`0x00F6B6A1`). All container header integers are **little-endian**.

### Header (`0x00000000 – 0x000003BB`)

| Offset | Size | Field / Value | Description |
| :--- | :--- | :--- | :--- |
| `0x000` | 8 | `4E 55 58 20 44 46 55 02` (`"NUX DFU\x02"`) | Container magic + format version (`2`) |
| `0x008` | 4 | `0x00F6B6A1` | Exact total file size in bytes |
| `0x00C` | 4 | `0x00000002` | Format/section flag or version |
| `0x010` | 2 | `0x9527` (`27 95`) | Target USB DFU Vendor ID (VID) |
| `0x012` | 2 | `0xC157` (`57 C1`) | Target USB DFU Product ID (PID) |
| `0x014` | 256 | `"JME STOMPBOX DFU\0..."` | Product / DFU name (null-padded) |
| `0x114` | 256 | `"SORAN\0..."` | Manufacturer / brand name (null-padded) |
| `0x214` | 16 | `"V1.1.0.x\0..."` | Firmware version tag (null-padded) |
| `0x224` | 12 | `"TEXT"`, `size=0x00000589`, `off=0x00F6B018` | Release notes text block (`[en]`, `[zh-CN]`, `[zh-TW]`) |
| `0x230` | 12 | `"BINA"`, `size=0x00F6AC5C`, `off=0x000003BC` | Packetized binary payload (`29,937 × 540` bytes) |
| `0x23C` | 12 | `"EXTR"`, `size=0x00000100`, `off=0x00F6B5A1` | Extra metadata trailer (256 zero bytes) |
| `0x248` | 372 | `0x00` padding | Reserved / unused directory entries |

### Sections

1. **`BINA` (`0x000003BC – 0x00F6B017`, `0x00F6AC5C` bytes):** Exactly **29,937** fixed-size **540-byte (`0x21C`)** DFU packets (`29,937 × 540 = 16,165,980`).
2. **`TEXT` (`0x00F6B018 – 0x00F6B5A0`, `0x00000589` bytes):** UTF-8 release notes tagged with `[en]...[/en]`, `[zh-CN]...[/zh-CN]`, `[zh-TW]...[/zh-TW]`.
3. **`EXTR` (`0x00F6B5A1 – 0x00F6B6A0`, `0x00000100` bytes):** 256 zero bytes.

---

## 2. DFU Packet Structure (`BINA`)

Each packet is **540 bytes (`0x21C`)**: a **28-byte (`0x1C`) header** followed by a **512-byte (`0x200`) payload**. Multi-byte numeric fields inside the packet header and Packet 0 metadata are **big-endian**.

```text
Offset  Size  Endian  Description
------  ----  ------  ----------------------------------------------------------
0x00    1     -       Progress percentage (0x01 .. 0x64 = 1% .. 100%)
0x01    1     -       Reserved (0x00)
0x02    2     BE      Command / packet type:
                        0x0001 = Start / metadata header (Packet 0)
                        0x0002 = Boot/config flash write (writes to 0x60010000)
                        0x0004 = Main firmware flash write (writes to 0x60040000)
0x04    8     -       Reserved (0x00)
0x0C    4     BE      Sequence / block index:
                        0x00000000 .. 0x000074EE (Packets 1 .. 29,935)
                        0xFFFFFFFF = Final block & commit (Packet 29,936)
0x10    12    -       Reserved (0x00)
0x1C    512   -       Payload data
```

### Packet 0 (`cmd = 0x0001`, file offset `0x000003BC`)

Payload bytes `0x00..0x0F` are obfuscated with a simple **bitwise NOT (`byte ^ 0xFF`)**:

| Payload Offset | Raw Bytes | Bitwise NOT (`~b`) | Meaning |
| :--- | :--- | :--- | :--- |
| `+0x00 .. +0x06` | `BE BA D2 CE CF CF A7` | `"AE-100X"` | Hardware / board identifier verified by `m_dfu` |
| `+0x07` | `0x00` | *(null separator)* | String terminator |
| `+0x08 .. +0x0F` | `A9 CE D1 CE D1 CF D1 87` | `"V1.1.0.x"` | Version string saved to flash `0x6003E000` on finish |
| `+0x10 .. +0x17` | `00 00 00 00 00 00 00 00` | `0` | Unused / reserved (`uint32 BE` fields) |
| `+0x18 .. +0x1B` | `00 E9 E0 00` | `0x00E9E000` (BE) | Total payload size (`29,936 × 512 = 15,327,232` bytes) |

### Packets 1 .. 29,935 (`cmd = 0x0004`)

Each packet carries 512 bytes of contiguous flash data for `0x60040000 + (seq * 0x200)`. Together these 29,935 packets yield `15,326,720` bytes (`0x00E9DE00`).

### Packet 29,936 (`cmd = 0x0004`, `seq = 0xFFFFFFFF`, progress = `0x64`)

Carries the final 512 bytes (`0x00E9DE00..0x00E9DFFF`, containing `0x3F800000` / `1.0f` at `+0x1FC`) and triggers finalization.

---

## 3. Device-Side Flashing Behavior (`m_dfu`)

Disassembly of `m_dfu` (located at `raw_firmware` offset `0x00140000`, executed from ITCM `0x00000000`, handler at `0x0000CB80–0x0000CE50`) reveals the exact update state machine:

1. **USB Enumeration:** `m_dfu` presents USB Device Descriptor `VID = 0x9527`, `PID = 0xC157`, product string `"AE-100 DFU"`.
2. **Metadata Check (`cmd = 1`):**
   * Bitwise-inverts (`mvns`) bytes from Packet 0 and compares the board ID against `"AE-100X"` (`0x0000F8CC`).
   * Bitwise-inverts the version string (`"V1.1.0.x"`) into RAM at `0x2000008C`.
   * Sets a "header accepted" flag (`[r6, #0x13] = 1`).
3. **Flash Programming (`cmd = 4`):**
   * Maintains a running byte offset at `0x2000231C`, initialized to `0` on `seq == 0`.
   * Whenever `(offset & 0xFFFF) == 0` (every 64 KB boundary), calls the FlexSPI 64 KB block erase routine (`0x0000B830`) on `0x60040000 + offset` and toggles status LEDs (`0x0000D8B4` / `0x0000D8CC`).
   * Writes each 512-byte payload directly to `0x60040000 + offset` via FlexSPI page program (`0x0000B92C`).
4. **Commit (`seq == 0xFFFFFFFF`):**
   * Writes the final 512-byte block, then calls `0x0000CE3C`, which erases the 4 KB sector at **`0x6003E000`** (`0x0000B7D4`) and programs the 9-byte version string from `0x2000008C`.
5. **Secondary Mode (`cmd = 2`):**
   * Erases 4 KB sectors and writes starting at **`0x60010000`** (boot/config region). Not used by standard V1.1.1 `.bin` updates.

---

## 4. Security & Brick-Safety Assessment

* **No Cryptographic Verification:** `m_dfu` performs **no RSA/ECDSA signature verification, no decryption, and no SHA/CRC checksum** over the firmware payload. Any properly formatted `NUX DFU\x02` file with matching VID/PID (`0x9527`/`0xC157`) and `"AE-100X"` Packet 0 header will be flashed directly.
* **Host Updater (`Device Firmware Updater 1.0.0.dmg`):** Built with JUCE + `libusb` / `IOHID`. It parses the `NUX DFU\x02` container, matches the connected device's VID/PID, displays the `TEXT` release notes, and streams the 540-byte `BINA` packets over USB.
* **CRITICAL Brick-Safety Warning:**
  * The Stage-0 bootloader at `0x60000000–0x6000FFFF` is **never touched** by `cmd = 4` DFU updates.
  * However, **`m_dfu` itself lives at `0x60180000` (`raw_firmware` offset `0x00140000`)**, which *is* overwritten during every full DFU update!
  * **Rule:** Always preserve `0x00140000–0x0014FFFF` bit-for-bit when repacking custom firmware. If your custom `master` or `jme3` crashes on boot, holding both footswitches during power-on will still launch the intact `m_dfu` so you can recover over USB. Corrupting `0x00140000` would break USB DFU and require hardware recovery (NXP ROM Serial Download Mode or SWD).
