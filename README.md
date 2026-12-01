# Panasonic Lumix DMC-FT2 / DMC-TS2 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (12 388 functions / 531 065 lines of C)** for the **Panasonic Lumix DMC-FT2 / DMC-TS2** (Venus Engine HD II (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `9a5aa51323e8408a200c9d1bb5819bd2`.
  - Roundtrip verified: `SHA-256 = 22727f80311ab74488b6fcad28d11f9df4a857eab0bd6dfdad1500aea34a89f2`.
- **Full C Decompilation Included (`decompiled/ft2_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77880000`** (`mn10300:LE:32:default`).
  - **12 388 functions** decompiled (**99.81% clean**, **531 065 lines of C**, ~12.88 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 15 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/ft2_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77880000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 15 extracted partitions + `partitions.json` |
| `FT2__V11.bin` / `FT2__V11_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `FT2_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FT2__V11.bin
node lumix_fw_tool.mjs decrypt FT2__V11.bin FT2__V11_DECRYPTED.bin
node lumix_fw_tool.mjs scan FT2__V11_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FT2__V11_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FT2__V11_DECRYPTED.bin decrypted_partitions FT2_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FT2_MOD_DEC.bin FT2_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin ft2_program.elf auto
```
