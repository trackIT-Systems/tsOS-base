# tsOS-base
[![Build tsOS-base Images](https://github.com/trackIT-Systems/tsOS-base/actions/workflows/build.yml/badge.svg)](https://github.com/trackIT-Systems/tsOS-base/actions/workflows/build.yml)
![GitHub Release](https://img.shields.io/github/v/release/trackIT-Systems/tsOS-base)

tsOS-base is a Raspberry Pi OS Lite (Debian Trixie) **arm64** image for unattended field sensor stations (Raspberry Pi 3+ / Compute Module).

The root filesystem is read-only with a persistent overlay. Partition layout, overlayroot, and first-boot repartitioning are described in [docs/architecture.md](docs/architecture.md).

## What's in the image

- **tsconfig** — web and BLE configuration
- **Caddy** reverse proxy with **Filebrowser** at `/data/`
- **Mosquitto** MQTT broker and **tstelemetry** device health reporting (MQTT as CSV, JSON and CBOR, daily CSV files; [docs/telemetry.md](docs/telemetry.md))
- **pyenvsense** — SHT3x / SHT4x environmental sensors
- **Chrony** + **gpsd** time sync
- **WittyPi 4** RTC / power management via **tsschedule**
- **WireGuard**, LTE via ModemManager (Huawei / Brovi E3372, Teltonika TRM200)
- Victron SmartSolar readout over BLE advertisements and/or the VE.Direct cable (**smartsolard**, with the `smartsolar` CLI): MQTT as CSV, JSON and CBOR, rate-limited, and daily CSV files ([published topics and formats](https://github.com/trackIT-Systems/pysmartsolar/blob/main/docs/outputs.md))
- SolarLife MPPT readout over BLE (**solarlifed**, with the `solarlife` CLI): MQTT as CSV, JSON and CBOR, rate-limited, and daily CSV files ([published topics and formats](https://github.com/trackIT-Systems/pysolarlife/blob/main/docs/outputs.md))

## Download and flash

Images are published in [GitHub Releases](https://github.com/trackIT-Systems/tsOS-base/releases). The arm64 image runs on Raspberry Pi 3 and newer.

Flash with Raspberry Pi Imager or `dd`. Each release also has a block map (`.img.bmap`), so `bmaptool copy` (and tsflash) only write the blocks that hold data: unzip the image next to its `.img.bmap` and run `bmaptool copy tsOS-base-arm64-<version>.img /dev/sdX`. Default hostname is `tsos-default-name` ([boot/firmware/cmdline.txt](boot/firmware/cmdline.txt)).

## First access

**SSH:** user `pi`, password `natur`. Drop a public-key file at `/boot/firmware/authorized_keys` on the card; sshd reads it in place for `pi` ([20-tsos-authorized-keys.conf](etc/ssh/sshd_config.d/20-tsos-authorized-keys.conf)), so added or removed keys apply at the next login. `root` is reachable via SSH with a manufacturer key ([root/.ssh/authorized_keys](root/.ssh/authorized_keys)), independent of the boot partition, and with a password only if the image was built with `TSOS_ROOT_PASSWORD` — see [docs/security.md](docs/security.md).

**Wi-Fi hotspot:** SSID follows the hostname (default `tsos-default-name`), PSK `BirdsAndBats` (a config bundle can replace the profile with its own `hotspot.nmconnection`; the SSID always follows the hostname). The station is `169.254.0.1` ([hotspot.nmconnection](etc/NetworkManager/system-connections/hotspot.nmconnection)). An optional client network is defined in [station.nmconnection](etc/NetworkManager/system-connections/station.nmconnection).

**Web:** Caddy on port 80 — tsconfig at `/`, Filebrowser at `/data/` ([Caddyfile](etc/caddy/Caddyfile)) — and optionally HTTPS on port 443 with a self-signed, per-device certificate (no redirect from HTTP). Both ask for a login first: user `pi`, the same password as SSH (default `natur`); staff can use `root` and its password if the image has one. The BLE gateway uses the same password. Avahi (mDNS, IPv4 only) advertises `<host>.local` with HTTP (`_http._tcp`), WebDAV (`_webdav._tcp`) and SSH/SFTP (`_ssh._tcp`, `_sftp-ssh._tcp`).

## Boot configuration

Runtime settings live on the VFAT boot partition (`/boot/firmware` on the Pi). Edit on the card, then reboot.

| File | Purpose |
| --- | --- |
| [`cmdline.txt`](boot/firmware/cmdline.txt) | `systemd.hostname=`, `timezone=`, first-boot `repartition` |
| `mosquitto.d/` | Extra Mosquitto broker configs (`include_dir`). A listener added here refuses anonymous clients unless the file allows them |
| [`envsense.yml`](boot/firmware/envsense.yml) | Environmental sensors (`pyenvsense`) |
| `wireguard.conf` | WireGuard interface (symlinked to `/etc/wireguard/`) |
| `authorized_keys` | SSH keys for `pi`, read in place by sshd (only - `root`'s keys are separate, see [docs/security.md](docs/security.md)) |
| `geolocation` | Static GPS coordinates (symlinked to `/etc/geolocation`) |

Deeper filesystem and overlay details: [docs/architecture.md](docs/architecture.md).

## Storage

`/data` is the station data volume: ExFAT `datafs` after first-boot repartition, or a USB disk bind-mounted by `devmon`. Filebrowser roots at `/data`. Reachable over HTTP at `/data/` (login required), over **WebDAV** at `http://<host>/data/dav/data/` (user `pi`, the `pi` password; plain HTTP, so prefer the hotspot or a VPN) and over SSH/SFTP as `pi`.

## Updates

`tsupdate` applies OTA images using Raspberry Pi tryboot, with automatic rollback if the new image fails to boot. Operator overview: [docs/updatability.md](docs/updatability.md). Daemon details: [usr/local/src/tsupdate/README.md](usr/local/src/tsupdate/README.md).

## Hardware

- WittyPi 4 RTC and power scheduling (`tsschedule`)
- UART0 on the GPIO header (Pi 5); USB OTG (Pi 4)
- I2C bus 1 at 400 kHz; second bus via `dtparam=i2c_vc=on`
- GPS via gpsd; static fallback `/boot/firmware/geolocation`
- Huawei / Brovi E3372 LTE sticks (E3372-325, E3372h-320, E3372h-153) in modem mode via NetworkManager and ModemManager ([modemmanager-e3372](https://github.com/trackIT-Systems/modemmanager-e3372))
- Teltonika TRM200 LTE via NetworkManager and ModemManager ([modemmanager-meig-asr](https://github.com/trackIT-Systems/modemmanager-meig-asr))
- Hardware watchdog: [docs/watchdog.md](docs/watchdog.md)

## Build

Images are built with [pimod](https://github.com/Nature40/pimod) `v0.11.0` ([docker-compose.yml](docker-compose.yml)):

```sh
docker-compose run --rm pimod pimod.sh tsOS-base.Pifile
```

Optionally set `TSOS_ROOT_PASSWORD` to give `root` a real password (otherwise it stays locked, the
default) — see [docs/security.md](docs/security.md), "Root password (build-time, optional)":

```sh
TSOS_ROOT_PASSWORD=<your-password> docker-compose run --rm pimod pimod.sh tsOS-base.Pifile
```

See [docs/build.md](docs/build.md) and [docs/structure.md](docs/structure.md).

## Further reading

- [Architecture](docs/architecture.md) — overlayroot, partitions, services
- [Build system](docs/build.md) — Pifile and CI
- [Project structure](docs/structure.md) — repository layout
- [Updatability](docs/updatability.md) — dual-boot / tryboot
- [Hardware watchdog](docs/watchdog.md)
- [Time](docs/time.md) — trusted clock, which services wait for it
- [Developer docs index](docs/README.md)
