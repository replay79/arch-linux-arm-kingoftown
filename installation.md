# Installation and kernel build

This guide condenses the main custom-kernel installation path in the supplied 25-page tutorial. The source's later pages contain an alternate prebuilt-kernel recipe and debugging notes; they are not mixed into this primary path.

## Requirements
- HP Kingoftown Chromebook in developer mode
- Linux build host (the source used Debian in VirtualBox, 4 CPUs, 6 GB RAM, 30 GB disk)
- USB drive of at least 8 GB; it will be erased
- USB access passed through to the VM whenever working on the drive

The source lists these Debian/Ubuntu packages:

```sh
sudo apt install build-essential bc flex bison libssl-dev libelf-dev \
  libncurses-dev dwarves git gcc-aarch64-linux-gnu device-tree-compiler \
  u-boot-tools vboot-kernel-utils cgpt parted libarchive-tools lz4 wget
```

## Enable USB boot

In the ChromeOS text console (Ctrl+Alt+F2), sign in as `chronos` and run:

```sh
sudo enable_dev_usb_boot
sudo crossystem dev_boot_usb; echo
```

The tutorial expects the second command to print `1`.

## Build the kernel

The tutorial uses the upstream Linux repository and an ARM64 cross compiler:

```sh
git clone --depth 1 https://github.com/torvalds/linux.git ~/linux
cd ~/linux
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
```

The source emphasizes that there is no initramfs in this setup. Drivers needed to reach the USB root filesystem and initialize the display must be built in (`=y`), not modules (`=m`). It enables USB, Qualcomm PHY/SoC, DRM/display, ChromeOS EC, serial console, pstore, cryptographic, audio-clock, Landlock, and HID options. The full option list is in the original tutorial's page 3; check each option against the kernel version being built.

The source's configuration commands conclude with:

```sh
./scripts/config --set-str LSM "landlock,lockdown,yama,integrity,bpf"
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
```

Verify key settings in `.config`; the tutorial specifically calls out `USB_ONBOARD_DEV`, `USB_DWC3_QCOM`, `DRM_MSM`, `DRM_PARADE_PS8640`, `MMC_SDHCI_MSM`, `SC_LPASS_CORECC_7180`, and `SECURITY_LANDLOCK`. Every option required before root mount must be built in.

Build the image, device trees, and modules:

```sh
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image dtbs modules
rm -rf ~/modroot
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- INSTALL_MOD_STRIP=1 \
  modules_install INSTALL_MOD_PATH=$HOME/modroot
```

Do not run `make` with sudo in the kernel source directory.

## Package and sign the kernel

The source selects the Kingoftown device tree:

```sh
mkdir -p ~/pack
cd ~/pack
cp ~/linux/arch/arm64/boot/Image .
cp ~/linux/arch/arm64/boot/dts/qcom/sc7180-trogdor-kingoftown.dtb .
lz4 -f -9 Image Image.lz4
```

Create `kernel.its` with a FIT kernel image using `Image.lz4` (compression `lz4`, load and entry `0x80000`) and an FDT entry containing `sc7180-trogdor-kingoftown.dtb`. The full ITS source is on pages 4–5 of the original tutorial.

The source kernel command line is:

```sh
echo "console=tty1 console=ttyMSM0,115200n8 earlycon root=PARTUUID=%U/PARTNROFF=1 rootwait=60 panic=5 rw" > cmdline
mkimage -f kernel.its kernel.itb
vbutil_kernel --pack kernel.signed \
  --keyblock /usr/share/vboot/devkeys/kernel.keyblock \
  --signprivate /usr/share/vboot/devkeys/kernel_data_key.vbprivk \
  --version 1 --config cmdline --bootloader cmdline \
  --vmlinuz kernel.itb --arch arm
```

## Create the USB

Identify the USB device with `lsblk`. The source uses `/dev/sdX` as a placeholder. Replace it only after positively identifying the USB drive.

**The following erases the selected drive.**

```sh
printf 'label: gpt\nsize=64M, type=FE3A2A5D-4F32-41A7-B725-ACCC3285A309, name=KERN-A\ntype=0FC63DAF-8483-4772-8E79-3D69D8477DE4, name=ROOT\n' | sudo sfdisk --wipe always --wipe-partitions always /dev/sdX
sudo cgpt add -i 1 -P 15 -T 15 -S 1 /dev/sdX
sudo mkfs.ext4 -L ROOT /dev/sdX2
sudo mkdir -p /mnt/arch
sudo mount /dev/sdX2 /mnt/arch
wget http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz
sudo bsdtar -xpf ArchLinuxARM-aarch64-latest.tar.gz -C /mnt/arch
sudo cp -a ~/modroot/lib/modules/. /mnt/arch/lib/modules/
sudo dd if=$HOME/pack/kernel.signed of=/dev/sdX1 bs=1M
sync
sudo cmp -n $(stat -c %s ~/pack/kernel.signed) ~/pack/kernel.signed /dev/sdX1 && echo SAME
```

Bring the required Wi-Fi packages (`ell`, `iwd`, `qrtr-git`, and `rmtfs-git`, as listed by the tutorial for AArch64) onto the USB root filesystem's pacman cache, then unmount:

```sh
sudo cp *.pkg.tar.* /mnt/arch/var/cache/pacman/pkg/
sync
sudo umount /mnt/arch
```

## First boot

Boot the Chromebook from USB with Ctrl+U at the developer-mode screen. The source expects an Arch Linux ARM login prompt. It says to log in as root with the default password and change it immediately. Do not press Space at the developer-mode screen; the tutorial warns that this exits developer mode and wipes the drive.

## Internal storage (optional, destructive)

The source's internal-install section erases ChromeOS and the internal eMMC. Complete the Wi-Fi firmware step first, preserve the USB as a recovery backup, and verify the internal device name. The tutorial identifies `/dev/mmcblk1` as the internal drive on its tested unit and `/dev/sda` as the boot USB, but these names must not be assumed on another setup. See page 10 of the source PDF for the exact copy procedure.
