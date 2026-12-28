# MCTX Firmware

Prebuilt firmware for **MCTX**, a helicopter-focused radio firmware for the
**RadioMaster TX16S MK3** and **RadioMaster TX15**.

This repository only hosts release files (see [Releases](../../releases)).

> **Status:** public test versions, for the TX16S MK3 only. The TX15 follows once it has been tested.

## Which file do I need?

Each release has one UF2 file per radio. Pick the one that matches your radio **exactly**:

| Radio                  | File                       |
|------------------------|----------------------------|
| RadioMaster TX16S MK3  | `mctx-tx16smk3-<date>.uf2` |
| RadioMaster TX15       | `mctx-tx15-<date>.uf2`     |

A release is named after its date (UTC), for example `2026.12.28`. The file name also has
the time of the build; the radio shows the same date and time as its firmware version.

Each UF2 contains the MCTX firmware **and** the MCTX bootloader. Flashing it
replaces the bootloader on your radio as well (see [Bootloader](#bootloader)).

## Compatibility

| | Made for | Notes |
|---|---|---|
| Rotorflight | firmware 4.5.x (Rotorflight 2.2) and 4.6.0 (Rotorflight 2.3) | MSP API 12.8 or newer is required |
| ExpressLRS | 3.x and 4.x transmitter modules | the module menu follows 3.5.3 and 4.0.0; receiver and module must run the same major version |

Every release says which versions it was tested with.

## Before you flash — please read

- **Wrong radio = bricked bootloader.** Because the UF2 also writes the bootloader,
  flashing the TX15 file onto a TX16S MK3 (or the other way round) leaves the radio
  with no USB and a blank screen. Recovery needs the STM32 system bootloader
  (BOOT0) and `dfu-util`.
- If the radio does not start normally after flashing, or its power
  LED stays solid red, do not fly — flash again.
- **Always check your models on the bench** (control directions, failsafe, throttle
  hold) before the first flight on a new firmware.

## How to flash

1. Download the UF2 file for your radio.
2. Switch the radio off. Hold both horizontal trims towards the center and switch it on:
   the bootloader starts.
3. Connect the radio to the computer by USB. A drive named `EDGETX_UF2` or `MCTX_UF2`
   appears.
4. Drag the UF2 file onto that drive and wait until the radio shows 100 %.
   **If it stops before 100 %, do not unplug: drag the same file onto the drive once more.**
5. Unplug the USB cable. The radio starts MCTX.
6. For spoken announcements, install the voice pack of the release: with MCTX running, connect
   USB, choose **Storage**, and copy the `SOUNDS` folder from the ZIP to the top level of the
   radio's drive.

## Bootloader

The MCTX bootloader is the [EdgeTX](https://github.com/EdgeTX/edgetx) v2.12.6
bootloader with two changes. Its name: the title shows "MCTX Bootloader", and the USB
drive is labelled `MCTX_UF2` instead of `EDGETX_UF2`. And it accepts a UF2 file whose
parts arrive in any order, as some computers send them. EdgeTX firmware still flashes
and runs with it, and you can go back to EdgeTX at any time.

The bootloader is licensed under the GNU GPL v2. Its source and build instructions
are in [`bootloader/`](bootloader/).

## Feedback

Questions, bug reports and feature requests are welcome on the
[download page](https://flywithting.pages.dev/rc/downloads), where you can post a
public comment or a private message.

## Disclaimer

MCTX is provided free of charge, **as is, without any warranty**. Flying radio-
controlled aircraft is potentially dangerous; you use this firmware entirely at
your own risk. MCTX is an independent project and is not affiliated with or
endorsed by RadioMaster or the EdgeTX project.
