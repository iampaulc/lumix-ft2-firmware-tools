# Panasonic Lumix DMC-FT2 / DMC-TS2 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FT2 / DMC-TS2
- **SoC / CPU**: Venus Engine HD II (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FT2__V11.bin` (v1.10, `10825216` bytes / `0xa52e00`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `9a5aa51323e8408a200c9d1bb5819bd2` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `22727f80311ab74488b6fcad28d11f9df4a857eab0bd6dfdad1500aea34a89f2`
- **SDRAM Load Address (VMA)**: `0x77880000`
- **Ghidra 12.2 C Decompilation**: **12 388 functions** (**99.81% clean**, 531 065 lines, 12.88 MB) in `decompiled/ft2_program_all.c`

---

## 2. Partition Table (15 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x4d8000` (4960 KB) | `0x00010000` |
| `02` | `storage` | `0x4dc600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x4dc600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x4de600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x4e0600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x4e3600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x4e8600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x4f8600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x520600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x760600` | `0x280000` (2560 KB) | `0x00888000` |
| `11` | `ninsho_fc1` | `0x9e0600` | `0x4000` (16 KB) | `0x01234000` |
| `12` | `ninsho_fc2` | `0x9e4600` | `0x1c000` (112 KB) | `0x01238000` |
| `13` | `frame_pack` | `0xa00600` | `0x50000` (320 KB) | `0x01254000` |
| `14` | `avchd_info` | `0xa50600` | `0x2800` (10 KB) | `0x012a4000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FT2 v1.10 ===
Partitions: 15
Program VMA (detected): 0x77880000
Free Code Cave (0xFF) : 0x4c7488..0x4d7fff (66.9 KB)
  DMC-          -> 0xff10:"DMC-FT2", 0x34fb8c:"DMC-GF1"
  .upd          -> 0x388c5b:"A:\\FT2e.upd", 0x388c66:"A:\\FT2.upd"
  .AHX          -> 0x388be0:"\\FT2.AHX", 0x388bea:"\\FT2E.AHX"
  FIRMWARE.BIN  -> 0x360035:"B:\\FIRMWARE.BIN", 0x360045:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x360017:"wB:\\ROMDATA.BIN", 0x360026:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x334087:"wB:\\SETUP.ADJ", 0x334095:"A:\\SETUP.ADJ"
  .RW2          -> 0x36483a:".RW2", 0x388d08:".RW2"
  .RAW          -> 0x364840:".RAW", 0x388d02:".RAW"
  AVCHD         -> 0x321d88:"wAVCHD_ROOT", 0x32246d:"w\\PRIVATE\\AVCHD", 0x322474:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xf2412
```
