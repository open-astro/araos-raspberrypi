# AraOS for Raspberry Pi

<img src="docs/araos-logo.png" alt="AraOS logo" width="240">

AraOS for the **Raspberry Pi 3B+, 4, and 5**: a
[Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/)
(arm64, no GUI, Debian 13 "Trixie") based image with a WiFi access point and everything ready for
[AlpacaBridge](https://github.com/open-astro/AlpacaBridge).

**One image covers all three boards** - Raspberry Pi firmware selects the
right kernel/device tree automatically. The OS **runs from the microSD
card** - flash it, insert it, power on.

## Supported hardware

| Device | Kernel | Status |
|--------|--------|--------|
| Raspberry Pi 5 | Raspberry Pi OS stock | ✅ Validated |
| Raspberry Pi 4 | Raspberry Pi OS stock | ✅ Validated |
| Raspberry Pi 3B+ | Raspberry Pi OS stock | ✅ Validated |

> **ZWO EAF/EFW:** the stock Raspberry Pi OS kernel ships with HIDRAW
> enabled, and the image bakes in a udev rule granting device access, so ZWO
> HID accessories should work out of the box. Validation on hardware (as done
> for the Orange Pi 4 Pro image) is pending.

## Install

### 1. Download + flash

Grab the latest `openastro-raspberrypi.img.xz` from the
[Releases](../../releases) page and flash it to a microSD card (8 GB+) with
[Raspberry Pi Imager](https://www.raspberrypi.com/software/),
[balenaEtcher](https://etcher.balena.io/), or `dd`:

```bash
xzcat openastro-raspberrypi.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
```

(Use Imager's "No customisation" option - credentials and WiFi are already
baked in.)

### 2. Boot

Insert the microSD and power on. The board boots and runs entirely from the
SD card - leave it in.

## First boot defaults

| Setting | Value |
|---------|-------|
| Hostname | `openastro` (`openastro.local` via mDNS) |
| Login | `astro` / `astro` - **change immediately:** `passwd` |
| WiFi AP | `OpenAstro-XXXX` (2.4 GHz, ch 6), password `12345678` |
| AP address | `172.24.1.1` (DHCP for clients) |
| Ethernet | DHCP |

`XXXX` is the last 4 hex digits of the board's WiFi MAC address (e.g.
`OpenAstro-915D`), applied automatically on first boot so multiple boards in
the same place each get a unique hotspot name.

**Connecting**

- **On the hotspot** (`OpenAstro-XXXX`): `ssh astro@172.24.1.1`. This always
  works: the access point starts automatically at every boot.
- **On your network** (Ethernet or WiFi): `ssh astro@openastro.local`, or the
  IP address your router assigned. `.local` names work on macOS, iOS,
  Windows 10/11 and most Linux desktops.
- **`openastro.lan`** works only if your router registers device names
  (OpenWrt and GL.iNet do; many routers do not).
- **If you change the hostname**, use `<new-name>.local`.

### WiFi: hotspot and your home network

**Can it do both at the same time? Yes.** The hotspot stays on when the
board joins your own WiFi network.

- **Join your network** from the WiFi card in AlpacaBridge's web page, or with
  `sudo nmcli dev wifi connect <SSID> password <pass>`.
- **The board is then reachable both ways**: `172.24.1.1` on the hotspot, and
  `openastro.local` on your network.
- **Both share one radio, so they also have to share one WiFi channel.** The
  hotspot starts on 2.4 GHz channel 6. If the connection drops, especially on
  a 5 GHz network, join your router's 2.4 GHz network instead or use Ethernet.
- **Ethernet works alongside the hotspot** and is the most reliable choice.

Joining a network with the hotspot on was tested on the Raspberry Pi 3B+, 4
and 5 (2026-08-17).

The hotspot runs on its own virtual interface (`ap0`) and your network on
`wlan0`, both managed by NetworkManager.

## AlpacaBridge

[AlpacaBridge](https://github.com/open-astro/AlpacaBridge) is **preinstalled**
from the OpenAstro apt repository, so the board works at a dark site straight
from the flash - no internet required. When the board does have internet, it
stays current with `sudo apt update && sudo apt upgrade`.

## Build the image yourself

The release image is built from a stock Raspberry Pi OS Lite (arm64) image
plus the AraOS layer. On an **aarch64** host (an arm64 Debian box, or a
Pi itself - it's a native chroot, no emulation):

```bash
# 1. grab the latest Raspberry Pi OS Lite arm64 image
wget https://downloads.raspberrypi.com/raspios_lite_arm64/images/raspios_lite_arm64-2026-06-19/2026-06-18-raspios-trixie-arm64-lite.img.xz

# 2. bake in the OpenAstro layer and repack
sudo apt install parted e2fsprogs dosfstools
sudo build/build-openastro-image.sh 2026-06-18-raspios-trixie-arm64-lite.img.xz images/openastro-raspberrypi.img.xz
```

- [`build/build-openastro-image.sh`](build/build-openastro-image.sh) - customizes
  the Raspberry Pi OS image in a chroot and produces a compressed, flashable
  `.img.xz`.
- [`openastro/openastro-setup.sh`](openastro/openastro-setup.sh) - the AraOS
  layer (WiFi AP, baked-in credentials, ZWO udev rule). Idempotent; also
  runnable directly on a booted Raspberry Pi OS board.

## Sibling projects

- [araos-orangepi-4pro-a733](https://github.com/open-astro/araos-orangepi-4pro-a733)
  - same AraOS layer for the Orange Pi 4 Pro (Allwinner A733).

## License

See [LICENSE.md](LICENSE.md).
