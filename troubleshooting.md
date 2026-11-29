# Kernel rebuild and troubleshooting

## Black screen

The source attributes a black screen to display drivers not being built into the kernel. It records enabling `DRM_MSM`, `DRM_PANEL_EDP`, `DRM_PARADE_PS8640`, and Qualcomm QMP PHY options, followed by `olddefconfig`. It later records that `DRM_MSM`, USB, and PHY options were still modules and had to be built in.

Because the tutorial targets a 7.4 release candidate, verify option names and resulting values in the actual kernel's `.config`; do not assume every historical option still exists.

## USB root disconnects during boot

The source specifically emphasizes `USB_ONBOARD_DEV=y`. It reports that when this is built as a module, the USB stick disconnects during boot with I/O errors. Drivers needed before the root filesystem is mounted must be built into the kernel when no initramfs is used.

## No sound card

The source identifies `SC_LPASS_CORECC_7180` as the audio clock driver. It reports that without this option the sound driver times out and no sound card appears. Rebuild with the option built in and verify with `aplay -l`.

## Rebuilding on the Chromebook

After booting from internal storage, the source documents native ARM64 kernel builds on the Chromebook. It recommends copying the running kernel config from `/proc/config.gz`, assigning a distinct `LOCALVERSION`, building the image/device trees/modules, installing modules, and packing/signing the kernel as before.

It recommends keeping a backup of the working signed kernel before writing a replacement to the internal kernel partition. Keep the USB boot system as a recovery route.

## pstore / ramoops boot logs

The tutorial's later pages record enabling `PSTORE`, `PSTORE_CONSOLE`, `PSTORE_RAM`, `SERIAL_QCOM_GENI`, and `SERIAL_QCOM_GENI_CONSOLE` to preserve boot logs. It then reads the ramoops console from ChromeOS under `/sys/fs/pstore`.

This section is debugging history from the source tutorial. Treat its steps as a diagnostic record for the author's setup, not as mandatory installation steps.
