# fujifilm-x100v-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X100V** (`FPUPDATE.DAT`, v3.01).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X100V** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v3.01, 50.14 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `18351a9a552c06ec9c70483abca1b74ab2a29fa139f19aef244e178045323591` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x280274.bin` | `0x280274` | 32-bit | `0xf21000` | `0x1150008` | 1 | `decompiled/stream_00_0x280274.c.gz` |
| `stream_01_0x560274.bin` | `0x560274` | 32-bit | `0x1ba0000` | `0x1baf588` | 1 | `decompiled/stream_01_0x560274.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
