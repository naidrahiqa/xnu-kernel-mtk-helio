# selene: Xiaomi Redmi 10 (selene)

| | |
| --- | --- |
| SoC | MT6769H / Helio G88 (`arch/arm64/boot/dts/mediatek/mt6768.toml`: 6x A55 + 2x A75, Mali-G52 MC2) |
| Panel | 1080 x 2400, video mode (`fb_base = 0x7e605000`, `fb_pitch = 4352`, `OVL0_2L` disabled) |
| Storage | eMMC (MSDC0 `0x11230000`, `xnusys` / `mmcblk0p56`, `4,295,983,104` bytes) |
| Memory | 6 GiB physical RAM (`0xc0000000–0x1bfff4fff` contiguous), `xnu_base = 0xc0000000`, `xnu_size = 0xfe000000` (3.97 GiB) |
| Verified | `2026-11-29`, `xnu-kernel-mtk-helio` branch `selene` (`5c30696` + `DARWIN27-INLINE-20261129.img` / `xnu-12377.121.6`) |

## What works

- **Loader & display (`mtkloader`)**: chainboots in front of Android (`7.1.12-Netanyahu`, KernelSU) on `boot_a` (64 MiB), returns cleanly to Android on `MENU_DEFAULT_XNU=0` (`marker = 0x4d0df000` in preserved ramoops ftrace zone), disables `OVL0_2L` boot logo plane and handles `fb_pitch = 4352` (`9c233a4`).
- **XNU 12377 + eMMC DMA + GPU clocks**: boots with `3.97 GiB` RAM, `MiniFairPlay: the service is up`, `emmc: DMA on: 4 MB in 52 ms (PIO 256 ms)`, `gpufreq: the GPU at 950 MHz` (`VGPU step 66, VSRAM_GPU step 82`), `metal_props` → `HakiosMetalDevice` exit `0` (`logs/darwin27-run5-20261129-fips-console.log` & `-pmsg.log`).
- **Darwin 27.2 (`24B119`) 560s session (`DARWIN27-INLINE-560S-20261129.img`)**: clean 560s boot with zero panics (`(no panic string)`), `FIPS_POST` passed (`18550 ms`), `Early boot complete` (`t+281.8s`), `SpringBoard` (`libhakios-sb.dylib`: `WallpaperKit`, `status bar` replaced) and `backboardd[38]` (`libhakios.dylib`: `8 of 8` `EAGLContext`, `camtl=1`) alive, `novatek` NT36672C SPI0 touch active, `mali` step 6/6 (`950 MHz`), `fb_flip` (`0x7e605000`/`0x7effd000`), returned cleanly to Android (`logs/darwin27-run7-20261129-560s-console.log`).
- **iOS 16.5 baseline (`hakios-xnu-kernel-selene`, `xnu-8796.121.2`)**: SpringBoard home screen reached on bare metal (`2026-11-22`, `cpus=4`, `mali=1`, `touchscreen=3`, `buttons=2`).

## What does not

- Darwin 27.2 (`24B119`) UI frame submission on `selene`: in the 560s run, `backboardd[38]` stayed at `2%` CPU (`0 clients, 0 buffers, 0 job chains, 0 pictures shown` on `mali` at `t+552s`, `fbgrab` `errno 22` at `t+557s`) and `SpringBoard` blocked in `xpc_connection_send_message_with_reply_sync`; also `cpufreq` left `A75s` at `1086 MHz` because `mtk_keys.c` checks `>= 1150 MHz`.
- `scp-sensors`, `battery-mt6358`, `connsys-mt6631`, `camera-s5kjn1`: not yet enabled in `selene/board.toml` / tested on Darwin 27.2.

## Where the values are from

- Physical RAM layout (`0xc0000000–0x1bfff4fff`), `ramoops` (`0x4d010000`, size `0xe0000`), and `xnusys` (`mmcblk0p56`, `4,295,983,104` B) read from live rooted Android `4.14.357` (`7.1.12-Netanyahu`, `ro.product.device = OP61EFL1`).
- Touch controller: Novatek `NT36672C` on `SPI0` (`0x1100a000`, `touchscreen=3`, `dea515e`).
- On `4.14.357` (`selene`), the XNU loader console log lands in `/sys/fs/pstore/console-ramoops-2`, and `/sys/fs/pstore/*` must be cleared before `boot-xnu.sh` if stale `pmsg-ramoops-0` is present.

## Yours to bring

- Rooted `boot_a` Android boot image (kept locally in `backup/`, never committed) and `fw-touch/hdl_firmware.img` pulled from your phone.
- Decrypted `iPhone12,1` Darwin 27.2 (`24B119`) IPSW images (`rootfs`, `cryptex-os`, `cryptex-app`) unpacked with `unzbm` on all three trees (`rootfs`, `cryptex`, `dyld-strip`).
