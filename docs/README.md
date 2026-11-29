# Soran Dual Stomp — Firmware Reverse Engineering Documentation

This directory documents the reverse engineering of the **Soran Dual Stomp** (and sibling **Dual Stomp Lite** / **Tiny Stomp**) firmware (`fw-1.1.1/JME-EN_V1.1.1_modified.bin`) and host updater (`fw-1.1.1/Device Firmware Updater 1.0.0.dmg`).

## Documents

* **[Platform & Hardware Architecture](platform.md)** — MCU/SoC identification (NXP i.MX RT106x Cortex-M7), external memory architecture, SDK/toolchain lineage, and peripheral inventory.
* **[DFU Container & Flashing Protocol](dfu-format.md)** — Byte-level specification of the `NUX DFU\x02` firmware container, 540-byte packet framing, device-side `m_dfu` flasher behavior, security posture, and brick-recovery considerations.
* **[QSPI Flash & Partition Map](flash-map.md)** — Complete layout of the 16 MB external FlexSPI NOR flash (`0x60000000–0x60FFFFFF`) and every identified code/data partition inside `JME-EN_V1.1.1_modified.bin`.
* **[Modding & Recompilation Roadmap](modding-roadmap.md)** — Recommended strategies for customizing, modding, and recompiling firmware (asset mods, hybrid C code-cave hooking, and full clean-room SDK builds), plus Ghidra setup instructions.

## Analyzed Artifacts

| File | Size | Description |
| :--- | :--- | :--- |
| `fw-1.1.1/JME-EN_V1.1.1_modified.bin` | 16,168,609 bytes (`0x00F6B6A1`) | `NUX DFU\x02` firmware package (V1.1.1) |
| `fw-1.1.1/Device Firmware Updater 1.0.0.dmg` | 1,879,065 bytes | macOS UDIF disk image containing JUCE + `libusb` DFU updater |
| `fw-1.1.1/Soran Dual Stomp, Dual Stomp Lite, Tiny Stomp Firmware V1.1.1 Release Notes.pdf` | 66,396 bytes | Official V1.1.1 release notes and DFU procedure |

## Key Findings at a Glance

* **SoC:** NXP **i.MX RT106x** (MIMXRT1061 or MIMXRT1062, ARM Cortex-M7F, Thumb-2, 160 IRQs).
* **Memory:** 16 MB external QSPI NOR Flash (`0x60000000`, FlexSPI1), external SDRAM (`0x80000000`, SEMC), on-chip ITCM (`0x00000000`) / DTCM (`0x20000000`) / OCRAM (`0x20200000`).
* **Software Stack:** Bare-metal NXP MCUXpresso SDK (`fsl_*` drivers, `fsl_os_abstraction_bm.c`), compiled with IAR Embedded Workbench for ARM.
* **OEM Lineage:** Cherub / NUX DFU platform (board ID `AE-100X`, internal codename `JME`, DFU USB VID `0x9527` / PID `0xC157`).
* **Security:** Firmware is **unencrypted and unsigned** — `m_dfu` only verifies the obfuscated `"AE-100X"` model string before flashing.
