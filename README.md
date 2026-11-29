# Arch Linux ARM on HP Kingoftown (Trogdor)

A device-specific community guide for running Arch Linux ARM on the HP Kingoftown Chromebook (Qualcomm SC7180, Trogdor family) with a mainline Linux kernel.

The source tutorial is dated November 4, 2026 and credits @Minty. It reports a Linux 7.4-rc1 setup with display, keyboard, Wi-Fi, and an XFCE desktop working. Later sections document sound setup and debugging history.

## Documentation
- [Installation and kernel build](docs/installation.md)
- [Wi-Fi, desktop, and sound](docs/network-desktop-audio.md)
- [Kernel rebuild and troubleshooting](docs/troubleshooting.md)
- [Source notes and limitations](docs/source-notes.md)

## Target
- Device: HP Kingoftown Chromebook
- Board family: Trogdor
- SoC: Qualcomm SC7180
- Architecture: ARM64 / AArch64
- Device tree: `sc7180-trogdor-kingoftown.dtb`

## Safety
**The disk commands are destructive.** Commands using `sfdisk`, `mkfs`, `dd`, or `/dev/mmcblk1` can erase the wrong drive if the device name is incorrect. Verify every target with `lsblk` immediately before writing. The internal-storage procedure erases ChromeOS and all data on the internal eMMC.

This is an independent guide, not an official Arch Linux ARM, Linux, or Chromebook project.

## Upstream references
- Linux kernel: https://github.com/torvalds/linux
- Arch Linux ARM: https://archlinuxarm.org/
- Trogdor kernel reference: https://github.com/hexdump0815/linux-mainline-on-arm-chromebooks

No repository-wide license is assigned in this initial publication. Confirm the rights and intended license for original material before adding one. Linux kernel code, ChromeOS firmware, and third-party components remain subject to their own licenses and terms.
