# Source notes and limitations

This repository is based on the user-supplied PDF, **Arch Linux ARM on Trogdor Chromebook**, 25 pages, dated November 4, 2026 and credited to @Minty.

## How the source is organized
- Pages 1–13: primary custom mainline-kernel installation, Wi-Fi, XFCE, internal storage, sound, and native kernel rebuild.
- Pages 14–18: a separate alternate path using a prebuilt Chromebook kernel, plus a FIT image example.
- Pages 19–25: debugging notes for display/USB built-in drivers and pstore boot logs.

The README and installation guide prioritize pages 1–13. The alternate recipe and debugging history should not be mistaken for one continuous sequence.

## Status claims preserved from the source

The opening page says display, keyboard, Wi-Fi, and XFCE work, while audio, sleep, and camera are not tested. Page 11 later documents a sound-card configuration and reports testing sound with Firefox/YouTube. This documentation preserves both statements and does not claim that sleep or camera were verified.

## Items to verify before treating this as a general-purpose release
1. Pin the exact Linux commit and record compiler, Debian, U-Boot tools, vboot utilities, and package versions. The source uses a shallow clone of the moving upstream default branch.
2. Re-check every Kconfig option against the exact kernel version. The source itself notes that some names may differ in a 7.4 release candidate.
3. Review every shell block against the original PDF before execution. PDF line wrapping can split commands across visual lines.
4. Test the USB partitioning and FIT/vboot procedure on a spare device. Confirm device names and partition identifiers.
5. Review redistribution rights for ChromeOS firmware and any bundled third-party binaries. This repository intentionally does not include firmware, private signing keys, or kernel source.
6. Decide on a license only after confirming ownership and scope. Do not imply that upstream Linux code or proprietary firmware is relicensed by this documentation.

## Known cautions from the source
- The internal eMMC installation erases ChromeOS and its data.
- The USB creation steps erase the selected USB device.
- The tutorial's 802.1X example contains placeholder credentials; never publish actual passwords.
- The headphone jack is explicitly not configured in the source guide.
- Sleep and camera remain untested in the source's opening status.
