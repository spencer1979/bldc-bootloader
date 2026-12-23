# bldc-bootloader

VESC-style bootloader for STM32F4-class MCUs (originally [vedderb/bldc-bootloader](https://github.com/vedderb/bldc-bootloader)). It lives in the top of flash (`0x080E0000` on 1 MB parts), copies a staged application image into the main application sectors, then resets via WWDG.

## Branches

| Branch | Purpose |
|--------|---------|
| `master` | Upstream-aligned baseline (no APM32-specific changes). |
| `apm32-a2` | **Geehy APM32F407RGT6 (A2)** support: Flash erase/program hardening for A2 errata (IRQ off + disable I/D-cache and prefetch during programming). Safe on STM32F405 as well. |

Firmware that targets APM32 SPEsc boards should use the matching application build from the `bldc` repo on branch `relese_7_00_APM32` (or your APM32 firmware branch) together with the bootloader images below.

## Prebuilt images (`apm32-a2`)

Built with `make build_args='-DHW_VER=60'` (SPEsc / MK5 class LED pinout: PB0/PB1). Same protocol and memory map as stock VESC Tool firmware updates.

| File | Description |
|------|-------------|
| `firmware/hw_ver_60/BLDC_4_Bootloader.bin` | Raw binary for SWD |
| `firmware/hw_ver_60/BLDC_4_Bootloader.hex` | Intel HEX for programmers |

Flash the bootloader once at **`0x080E0000`**, then flash the application at **`0x08008000`** (typical VESC layout). Use VESC Tool or SWD as usual.

## Build from source

Requires **GNU Make** and **arm-none-eabi-gcc** (e.g. STM32Cube CLT). On Windows, use **Git Bash**; plain PowerShell `make` often fails on `mkdir -p` / `rm` in ChibiOS rules.

```bash
# HW_VER=60 — SPEsc / many 75V boards (see build_all/rebuild_all)
make build_args='-DHW_VER=60'

# Outputs under build/ (not committed)
#   build/BLDC_4_Bootloader.bin
#   build/BLDC_4_Bootloader.hex
```

Other `HW_VER` values: see `build_all/rebuild_all` and board headers in the main VESC tree.

## APM32 A2 changes (`apm32-a2` branch)

APM32F407 **A2** silicon documents stricter rules for internal Flash programming (no interrupts; avoid running with I-cache/D-cache/prefetch active during program/erase). This branch wraps all erase/program work in `write_new_app()` with:

- `__disable_irq()`
- `FLASH_PrefetchBufferCmd(DISABLE)`, `FLASH_InstructionCacheCmd(DISABLE)`, `FLASH_DataCacheCmd(DISABLE)` before programming
- Cache reset and re-enable after `FLASH_Lock()`

Clock (HSI PLL 168 MHz), linker script, sector map, CRC, and update protocol are **unchanged** from upstream. No option-byte writes.

## Upstream

Based on Benjamin Vedder's bootloader. This fork is maintained for **spencer1979** custom hardware (APM32 SPEsc). Pull upstream fixes from `https://github.com/vedderb/bldc-bootloader.git` into `master`, then merge or cherry-pick into `apm32-a2` as needed.