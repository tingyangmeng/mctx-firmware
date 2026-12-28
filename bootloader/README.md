# MCTX bootloader — source

The bootloader inside every MCTX UF2 is built from the
[EdgeTX](https://github.com/EdgeTX/edgetx) source at tag **v2.12.6**, with one patch
applied: [`mctx.patch`](mctx.patch).

EdgeTX is licensed under the GNU General Public License v2; the patched bootloader is
distributed under the same license. The patch changes the names
and the UF2 writer:

- the bootloader title ("MCTX Bootloader (EdgeTX …)")
- the USB drive label (`MCTX_UF2` instead of `EDGETX_UF2`) and the copy hint that names it
- the first line of `INFO_UF2.TXT`
- the UF2 writer accepts the blocks of a file in any order

The UF2 layout, the `Board-ID`, the USB descriptors, the flash drivers and the SD-card
code are unchanged, so EdgeTX firmware still flashes and boots with this bootloader.

## Building it yourself

Requirements: git, CMake, Python 3 (with `pillow`, `lz4`, `jinja2`), and the
[Arm GNU Toolchain 14.2.rel1](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)
(`arm-none-eabi`) — the version EdgeTX builds with.

```bash
git clone --depth 1 --branch v2.12.6 https://github.com/EdgeTX/edgetx.git
cd edgetx
git submodule update --init --depth 1
git apply /path/to/mctx.patch

# PCB=TX16SMK3 for the TX16S MK3, PCB=TX15 for the TX15
cmake -S . -B build-tx15 -DPCB=TX15 -DCMAKE_BUILD_TYPE=Release
cmake --build build-tx15 --target arm-none-eabi-configure
cmake --build build-tx15/arm-none-eabi --target bootloader
# → build-tx15/arm-none-eabi/bootloader.bin
```

## Going back to the original EdgeTX bootloader

Build the bootloader as above but skip the `git apply` step, then write it with the
STM32 system bootloader (hold BOOT0 while powering on, connect USB):

```bash
dfu-util -a 0 -s 0x08000000:leave -D bootloader.bin
```

The same procedure recovers a radio whose bootloader was overwritten by the wrong UF2.
