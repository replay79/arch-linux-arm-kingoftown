# Wi-Fi, desktop, and sound

These notes follow the supplied tutorial's tested Kingoftown configuration. Hardware and package behavior can vary with kernel and firmware versions.

## Wi-Fi

The tutorial identifies the wireless chipset as WCN3990. It says the modem processor needs ChromeOS firmware and the `rmtfs` service, and that the stock service's modem partition lookup does not match this Chromebook's layout.

The tutorial's firmware-copy step must be performed while ChromeOS is still available. It copies the `sc7180-trogdor` firmware directory from the ChromeOS partition into `/lib/firmware/qcom/`. It then installs the previously downloaded AArch64 packages and changes the local rmtfs service override so its ExecStart uses `/usr/bin/rmtfs -s`.

The source setup enables iwd and rmtfs:

```sh
mkdir -p /etc/iwd
printf '[General]\\nEnableNetworkConfiguration=true\\n' > /etc/iwd/main.conf
systemctl enable --now rmtfs iwd
```

Then it scans and connects:

```sh
iwctl station wlan0 scan
iwctl station wlan0 get-networks
iwctl station wlan0 connect "Your Network"
ping -c 3 archlinux.org
```

The source also documents an 802.1X PEAP/MSCHAPv2 profile for networks requiring username and password. Do not place real credentials in a public repository or share them in issue reports.

## User account and XFCE

The tutorial updates package keys and the system, installs sudo, creates a wheel-group user, and configures a LightDM/XFCE desktop. Its package list includes Xorg, libinput, Mesa, XFCE, LightDM, and the GTK greeter. It recommends removing the default `alarm` account after creating a personal account and confirming sudo access.

## Sound

The tutorial's opening page says audio was initially untested, but page 11 later records a sound setup and test. It attributes the sound-card initialization requirement to `SC_LPASS_CORECC_7180`.

Check for the card:

```sh
aplay -l
```

The expected card name in the tutorial is `sc7180rt5682sma`. Install PipeWire, its PulseAudio/ALSA compatibility packages, WirePlumber, pavucontrol, and the XFCE PulseAudio panel plugin.

The source says to select the Pro Audio profile and set the built-in speaker sink to:

```sh
pactl set-default-sink alsa_output.platform-sound.pro-output-1
pactl set-sink-mute @DEFAULT_SINK@ 0
pactl set-sink-volume @DEFAULT_SINK@ 60%
```

It identifies output 1 as the built-in speakers. It notes that the headphone jack was not configured in this guide.
