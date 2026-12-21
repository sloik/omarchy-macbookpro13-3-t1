# Test log

## MacBookPro13,3 (15" 2016, Radeon Pro 450), Omarchy 4.5.0, kernel 7.2.15-1-omarchy — 2026-11-21

Whole-disk install, LUKS, no macOS. T1 firmware restored from a backup taken under Ubuntu.

| Item | Result |
| --- | --- |
| T1 after stage 1 + full power cycle | `05ac:1281` → `05ac:8600` (backup restored to `/boot/EFI/APPLE/EMBEDDEDOS`, checksums verified) |
| Stage 2, first try | failed: no pacman sync DBs on a fresh install; fixed by running `omarchy update` first |
| Touch Bar driver | apple-ib-drv 0.1 via DKMS; loaded at boot from modules-load.d, no hang; strip lit |
| Wi-Fi | NVRAM loaded (no `-2` for `.txt`), Band 2 present, 5220 MHz, −56 to −62 dBm |
| Audio | snd_hda_macbookpro (subsystem 0x106b3900); 440 Hz test tone heard on the speakers |
| Suspend | with install-suspend-15inch.sh: `PM: suspend entry (s2idle)` / `exit`, success=1 fail=0; screen back after keypress, unlock OK; 3 xHCI present, thunderbolt reloaded, Wi-Fi reconnected 5 GHz, T1 still `8600` |
| Touch Bar keys | Esc works; Fn + F1/F5/F12 produce key events (verified with \`wev\`); keyboard-backlight brightness key works |
| Touch Bar after suspend | lit after resume |
| Trackpad extras | natural scroll + lower-right right-click active after `hyprctl reload` |

Not yet checked: long sleeps,
driver rebuild after a kernel update, `rebuild-t1-firmware.sh` on hardware.

## MacBookPro13,3, Omarchy, kernel 7.3.6-17-omarchy — 2026-12-17

| Item | Result |
| --- | --- |
| Touch Bar after s2idle, driver with t1-touchbar PR #1 and #5 | lit and keys work after one sleep; no driver errors in the kernel log |
| T1 wakeup disabled (`t1-no-wake`) | 4 of 4 test sleeps held until the lid was opened; 1 of 5 without it |
| Keyboard backlight (`kbd-backlight-sleep`) | off while asleep, level restored on wake |
| Wake | opening the lid was enough, no keypress needed |
| Daily use 2026-12-17 to 2026-12-21 | overnight sleeps of up to 20 hours; Touch Bar back after each wake, no problems noticed |

The files were installed by hand; the updated `install-suspend-15inch.sh` was only run against a temporary directory.
