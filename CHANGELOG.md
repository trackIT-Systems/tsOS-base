# Changelog

All notable changes to tsOS-base are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Calendar Versioning](https://calver.org/) (`YYYY.M.PATCH`).

## [Unreleased]

## [2026.12.6] - 2026-12-23

Fix release of the 2026 line, from what the VHF test field in Schröck showed. Stations get it as an update in place, from 2026.5.2 or a later 2026 release.

### Changed

- tsconfig d64527c: the status page no longer loads the station on every poll. `/api/system-status` answers in a few milliseconds instead of about 0.57 s: it no longer blocks for 100 ms to measure CPU usage, and runs `tsupdate status` (a 0.5 s Python start) once instead of every 5 s. The page also loads the radiotracking and soundscapepipe configs once per refresh instead of twice. An open status page caused load spikes on a Pi 3B with radiotracking (TRACKER-51)
- `mqttutil.conf` no longer reads a SolarLife charge controller. Without a fixed address, every station connected to whichever SolarLife controller was in range: VHF stations without one reported the controller of an audio station nearby under their own name, and that station lost its own readings (TRACKER-50). tsOS-audio, whose stations have SolarLife controllers, adds the task back. An update in place does not touch the boot partition, so on updated stations the task stays until it is removed from `/boot/firmware/mqttutil.conf`

## [2026.12.5] - 2026-12-16

Intended final release of the 2026 line ([#56](https://github.com/trackIT-Systems/tsOS-base/issues/56), [#66](https://github.com/trackIT-Systems/tsOS-base/issues/66)), with fixes for what the field test of 2026.12.4 on two customer stations showed. Stations get it as an update in place, from 2026.5.2 or 2026.12.4.

### Changed

- vedirect_dump 2026.12.1: a VE.Direct block whose checksum does not match is dropped. vedirect_m8 kept its fields and returned them with the next valid block, so Victron readings had keys like `\x00LOAD` and values like 1.288 V for 12.88 V (5–55 % of the readings a day on hlnug-apus-fuldakass1)
- tsconfig 3b885cf: the BLE gateway stays up while the Bluetooth adapter cannot be powered (blocked by rfkill), instead of being restarted by the systemd watchdog every 2 minutes
- tsupdate 2026.12.1: the same code as before (fc96445), released with its version in `pyproject.toml`; `tsupdate --version` showed 2025.12.1

### Fixed

- Bluetooth is unblocked (rfkill) before bluetoothd starts. systemd-rfkill restores a saved soft block at every boot, so a station whose Bluetooth was blocked once kept it off for good, without the BLE gateway or SolarLife
- `envsense.service` starts only when `/boot/firmware/envsense.yml` exists. An update in place does not touch the boot partition, so a station updated from a release without envsense (2026.5.2) has no config; `envsensed` exited and was restarted every 6 seconds, forever. The file is in the boot partition of new images; on an updated station envsense stays off until a config is placed there

## [2026.12.4] - 2026-12-16

Intended final release of the 2026 line ([#56](https://github.com/trackIT-Systems/tsOS-base/issues/56), [#66](https://github.com/trackIT-Systems/tsOS-base/issues/66)). Stations get it as an update in place; it brings the Wi-Fi and BLE fixes below and tsupdate's boot slot support, from which they later update to 2027 automatically, once a 2027 release is marked stable.

Left out on purpose (they come with 2027): the security model (operator login, HTTPS, no sudo), standalone solar services and tstelemetry instead of mqttutil, Victron over BLE (2026 reads Victron over the VE.Direct cable), the robustness and logging fixes, the modem additions (E3372 modem mode, TRM200, gpsd) and the Raspberry Pi OS base update.

### Fixed

- The hotspot is WPA2-only on stations updated in place, too. `hostname.sh` sets the SSID with `sed -i` at every boot, which copies `hotspot.nmconnection` into the overlay's upper layer; on a station that ran an image from before the WPA2-only profile, that copy kept `proto=rsn;wpa;` and hid the image's profile, so the hotspot stayed in WPA/WPA2 mixed mode and iPhones could not join. The dispatcher script `90-hotspot-wpa2` now also drops WPA1 in the running access point; the profile file and the hotspot password stay as they are ([#83](https://github.com/trackIT-Systems/tsOS-base/issues/83))

## [2026.12.3] - 2026-12-15

Candidate for the final 2026 release, for the end-to-end test of the in-place update to 2027 ([#73](https://github.com/trackIT-Systems/tsOS-base/issues/73)): its tsupdate takes the one update across the security model boundary from a stable 2027 release.

### Changed

- tsupdate fc96445 ([#69](https://github.com/trackIT-Systems/tsOS-base/issues/69), [#71](https://github.com/trackIT-Systems/tsOS-base/issues/71)):
  - the update to 2027 is taken automatically once a 2027 release is marked stable (never from a pre-release); it is one xz-compressed delta from the final 2026 release (`.tar.xz` update files)
  - a new boot slot gets its release's kernel command line; only `systemd.hostname`, `timezone` and `cfg80211.ieee80211_regdom` carry over from the station (tsupdate#11). `tsupdate slot export` also keeps the release's default command line in `/usr/lib/tsos/boot-slot/cmdline.txt`

### Fixed

- tsupdate: a tryboot booted the old partition again on a Pi 3 or 4 when `config.txt` ended inside a model section such as tsOS-audio's `[pi5]`; the `cmdline=tryline.txt` entry now goes into an `[all]` section
- tsupdate: `restore` of an image whose name has dots in the version (`…-2027.0.14.zip`) failed, and so did restoring from a local file

## [2026.12.2] - 2026-12-14

Test release on the `release/2026` line with tsupdate's boot slot support, the base for the in-place update to 2027 ([#38](https://github.com/trackIT-Systems/tsOS-base/issues/38)). Its update file is the first to carry the new tsupdate to 2026 stations. Boot slots are tested by hand on Pi 3, Pi 4 (with WittyPi) and Pi 5; a fresh install of this image and the delta update to it are still to be tested ([#71](https://github.com/trackIT-Systems/tsOS-base/issues/71), [#73](https://github.com/trackIT-Systems/tsOS-base/issues/73)).

### Added

- Boot slots for the in-place update to 2027 ([#38](https://github.com/trackIT-Systems/tsOS-base/issues/38)). The image stays flat; on the first boot of this release (fresh install, or after the update from an earlier 2026 release is persisted), tsupdate moves the kernel set into `slot-rootfs/` (or `slot-clonefs/`) on the boot partition and boots it via tryboot. `config.txt` then only selects the slot (`os_prefix`); the kernel command line is `slot-<label>/cmdline.txt`. Each later update builds the other partition's slot from that partition, so kernel and root filesystem switch together and a failed boot falls back to both ([#67](https://github.com/trackIT-Systems/tsOS-base/issues/67), tsupdate#9, tsupdate#10)
- The image keeps its boot config and own overlays in `/usr/lib/tsos/boot-slot/` (`tsupdate slot export`, last build step) ([#67](https://github.com/trackIT-Systems/tsOS-base/issues/67))

### Changed

- tsupdate pinned to its current `main` (fe34d8b) with boot slot support, the fix for the reboot loop after a failed tryboot, the inactive partition derived from the booted disk, update archives extracted to `/data`, atomic boot file writes, and journal logging (new dependency `python3-systemd`). The daemon logs at WARNING by default. scheduleparse stays at 2025.2.2, so tsschedule evaluates schedules as before ([#71](https://github.com/trackIT-Systems/tsOS-base/issues/71))
- tsconfig writes hostname, timezone and regulatory domain into the active boot slot's `cmdline.txt` ([#68](https://github.com/trackIT-Systems/tsOS-base/issues/68))
- On a converted station, a change to the boot configuration by hand (`config.txt`) is replaced by the release's configuration at the next update

### Fixed

- The first boot's repartition cleanup also removes `repartition` from the boot slots' `cmdline.txt`, and only runs while the kernel command line has it (`ConditionKernelCommandLine=repartition`). tsupdate starts after it, so the boot slot conversion never copies the parameter into a slot ([#67](https://github.com/trackIT-Systems/tsOS-base/issues/67))

## [2026.12.1] - 2026-12-10

Test release on the `release/2026` line with the Wi-Fi, BLE and boot fixes backported from the 2027 line ([#56](https://github.com/trackIT-Systems/tsOS-base/issues/56)). It is not the final 2026 release: tsupdate's boot slot support for the later in-place update to 2027 ([#71](https://github.com/trackIT-Systems/tsOS-base/issues/71)) follows in that one. The base image (Raspberry Pi OS) stays as in 2026.9.1.

### Changed

- The update file is built from the latest 2026 release (here 2026.9.1) instead of the latest stable release (2026.4.1)
- Build with pimod v0.11.0 (Docker image, GitHub Action, and pidiff)
- Local builds keep apt's and pip's downloads and the release files in pimod's cache (pimod's `CACHE` and `INSTALL` from a URL), so a rebuild only downloads what changed. The cache is `~/.cache/pimod` on the host, shared with the variant repos' builds. See [docs/build.md](docs/build.md), "Download cache"
- Release files (FileBrowser, gitui) are downloaded by pimod's `INSTALL` on the build host instead of `curl`/`wget` in the image
- NetworkManager ignores the ECM interface of the Quectel EC200A (`2c7c:6005`, new `70-quectel-ec200a-nm-unmanaged.rules`): ModemManager connects it over PPP, and DHCP on the ECM interface left a dead default route via the modem's internal router
- bluetoothd runs with `--experimental` (new drop-in `bluetooth.service.d/tsos-experimental.conf`), so BLE clients can scan passively through BlueZ's AdvertisementMonitor API. Active scans get no scan responses while the hotspot is up, so chargers that only send connectable adverts were not found ([#60](https://github.com/trackIT-Systems/tsOS-base/issues/60))
- `tsconfig-ble.service` no longer `Requires=` tsconfig (`Wants=` instead): restarting tsconfig used to stop and restart the BLE gateway too, dropping every open BLE connection. It is now `Type=notify` with `WatchdogSec=60`, so systemd restarts a gateway that hangs ([#62](https://github.com/trackIT-Systems/tsOS-base/issues/62))
- Per-install Bluetooth address (new `tsos-bluetooth-address.service`, `/usr/local/sbin/tsos-bluetooth-address`): at every boot, after `bluetoothd` and before `tsconfig-ble`, the controller gets its own vendor prefix plus three random bytes that are stored in `/var/lib/bluetooth/tsos-address`, next to BlueZ's keys. On 2026, `/var/lib/bluetooth` is on the overlayroot tmpfs, so keys and address are new at every boot: phones see a new device instead of failing on a stale bond with the factory address. The serial in the advertisement stays the stable identity ([#62](https://github.com/trackIT-Systems/tsOS-base/issues/62))
- pysolarlife 1.1.1 with a compat `solarlife.client.read_device()` (branch `release/2026`, 50c28e6), so mqttutil's `[solarlife]` task scans passively. Like 1.1.1's daemon, it holds the connection between calls and retries connects (at most 50 s per call): with the 2.4 GHz hotspot up, connecting mostly fails, but an open link stays stable, so values arrive every minute once connected. Topic, keys and values are unchanged; a failed read now raises (mqttutil logs it) instead of publishing partial or empty values ([#61](https://github.com/trackIT-Systems/tsOS-base/issues/61))
- The data partition (`datafs`) is created with MBR type 7 instead of `c`, so macOS mounts it. Only newly flashed cards are affected ([#63](https://github.com/trackIT-Systems/tsOS-base/issues/63))

### Fixed

- The station keeps its plain `<host>.local` name: Avahi announces IPv4 only (`use-ipv6=no`, `publish-aaaa-on-ipv4=no`). The global IPv6 address that eth0 gets after the hotspot is up made Avahi see its own record as a conflict and rename the host to `<host>-2` ([#75](https://github.com/trackIT-Systems/tsOS-base/issues/75))
- No more failed chrony units when the RTC is valid at boot (`systemctl is-system-running` reported `degraded`): `chrony-wait-stop.path` triggered its oneshot service in a loop as long as `/run/systemd/timesync/synchronized` existed and failed with `trigger-limit-hit`; the service now stays active (`RemainAfterExit=yes`) and the trigger and start limits are gone. `chrony-wait.service` accepts exit status 1, which `chronyc waitsync` returns when the RTC shortcut stops it before the first NTP sync ([#77](https://github.com/trackIT-Systems/tsOS-base/issues/77))
- BLE gateway (tsconfig release/2026 backport, [#62](https://github.com/trackIT-Systems/tsOS-base/issues/62)): it registers with BlueZ again after `systemctl restart bluetooth` (it only logged "Advertisement … released" and stayed unfindable until restarted itself), advertises every 100 ms instead of 1280 ms, an aborted multi-part write no longer blocks later requests, a slow API no longer stalls other connections, responses use the connection's MTU, and the config upload and logs characteristics work again. The operator login of the main line is not part of it
- A device that rejoins the hotspot gets an address within seconds instead of after minutes. It asks to keep the address it had before; the hotspot's dnsmasq ignored such requests without logging them when it had no lease for the device (lease expired after 1 h, lost in a power cut, or a reinstalled station), and the device only asked for a new address after its own timeout (a Mac took over 2 minutes). dnsmasq now runs with `dhcp-authoritative` (new `etc/NetworkManager/dnsmasq-shared.d/10-tsos-dhcp-authoritative.conf`) and answers them right away ([#58](https://github.com/trackIT-Systems/tsOS-base/issues/58))
- Hotspot is WPA2-only again (`proto=rsn`, was WPA/WPA2 mixed mode, flagged as insecure by macOS and refused by some Android clients). A NetworkManager dispatcher script (`90-hotspot-wpa2`) drops the `WPA-PSK-SHA256` key management NetworkManager adds without PMF, which firmware without PMF support (Raspberry Pi 3 B) cannot advertise. It restarts the access point twice, because the Raspberry Pi 4 firmware (BCM4345/6) advertises the security settings of the previous start, so after a single restart clients still chose `WPA-PSK-SHA256` and were rejected as if the password were wrong ([#17](https://github.com/trackIT-Systems/tsOS-base/issues/17), [#19](https://github.com/trackIT-Systems/tsOS-base/issues/19), [#57](https://github.com/trackIT-Systems/tsOS-base/issues/57))

## [2026.9.1] - 2026-09-16

### Added

- `pyenvsense` environmental sensor daemon (`envsensed`) with default config at `/boot/firmware/envsense.yml` (SoC temperature)
- Second I2C bus enabled (`dtparam=i2c_vc=on`)

### Changed

- ARM I2C (bus 1) baud rate set to 400 kHz

### Fixed

- `hostname-config` no longer orders itself before `sockets.target`, which created a systemd cycle and skipped the unit at boot. It now runs as a `network-pre.target` service before Avahi and NetworkManager, and sets hostname/timezone via files instead of D-Bus (`hostnamectl`/`timedatectl`).

## [2026.7.2] - 2026-07-20

### Added

- Avahi daemon config restricting mDNS to `eth0` and `wlan0` (excludes macvlan and other virtual interfaces)

### Changed

- `hostname-config` runs before Avahi starts instead of restarting `avahi-daemon` after hostname changes
- Updated `tsconfig` (enforce fixed clock times for system maintenance, synchronize and verify file mtimes on updates, and improve Soundscapepipe configuration/UI for optional fields and disabled output devices)

### Fixed

- `tsupdate` preserves `cmdline.txt` modification (`mtime`) and access (`atime`) times during tryboot operations to prevent `tsconfig` from incorrectly treating it as newer than the source configuration

## [2026.7.1] - 2026-07-14

### Added

- `vcgencmd` Python module for reading Raspberry Pi firmware metrics
- `mqttutil` reporting of `vcgencmd` values (clocks, voltages, PMIC, throttling)
- Changelog documenting project history

### Changed

- Updated `tsconfig` and `tsschedule` (mqttutil.conf support, brownout recovery,
  `huaweicheck` / `wificheck` services, Docker CI on branch pushes)
- GitHub releases populated from changelog

## [2026.6.1] - 2026-06-01

### Added

- `wificheck` service for automatic Wi-Fi reconnection
- PMIC temperature and RP1 thermal reporting in `mqttutil`

### Changed

- `tsupdate` rsync behaviour improved

## [2026.4.1] - 2026-04-14

### Added

- Default configuration provisioning from zip archives
- Automatic application of available updates (`tsupdate`)

### Changed

- Niceness values for background services
- Custom `/boot/firmware` path for `tsconfig.yml`

### Fixed

- Invalid niceness value for `tsupdate`
- Restored Mosquitto configuration symlink

## [2026.3.3] - 2026-03-27

### Added

- Wi-Fi client (station) mode with connection priority

### Changed

- GitHub Actions workflow updates

## [2026.3.2] - 2026-03-03

### Added

- ModemManager data reporting in `mqttutil`

### Fixed

- Memory leak in `mqttutil`

## [2026.3.1] - 2026-03-02

### Changed

- `mqttutil` dependency updates
- OS version reported via `os-release`
- `hostname.sh` invoked without bash wrapper

### Fixed

- Solarlife git repository reference

## [2026.2.4] - 2026-02-27

### Added

- Solarlife BLE device readout

### Changed

- Reverted to `wpa_supplicant` for Wi-Fi (stability issues with NetworkManager)

## [2026.2.3] - 2026-02-27

_No user-facing changes._

## [2026.2.2] - 2026-02-27

### Added

- Solarlife library installation
- udev rule for Victron VE.Direct devices

### Changed

- WittyPi repository URL updated
- `tsupdate` support for downloading private update files
- WittyPi 4 module reinstalled for backward `mqttutil` compatibility

## [2026.2.1] - 2026-02-26

### Added

- Solarlife module
- Default `tsos.trackit-system.de` server configuration

### Removed

- Legacy WittyPi module

### Changed

- WittyPi path corrections

## [2026.1.2] - 2026-01-28

### Added

- `rpiboot` installation

### Changed

- `tsschedule` support for Raspberry Pi Compute Module 5
- Filebrowser update

## [2026.1.1] - 2026-01-21

### Added

- `tsflash` utility
- Explicit Wi-Fi channel configuration
- `/data` as Filebrowser working directory

### Changed

- `devmon` continues mounting on `fsck` errors
- Rate limit for `chrony-wait-stop`
- Returned to NetworkManager connection files (from Netplan)
- Removed `chronyd-restricted` in favour of plain Chrony

### Fixed

- Smooth `tsupdate` handling during boot

## [2025.12.6] - 2025-12-23

### Added

- `tsupdate` daemon installation and activation

## [2025.12.5] - 2025-12-22

### Added

- `tsupdate` over-the-air update system
- Automatic `pidiff` differential update file generation in CI

## [2025.12.4] - 2025-12-22

### Changed

- Updated Raspberry Pi OS base image
- Image shrink uses SHRINK instead of ZERO
- pimod v0.9.0

## [2025.12.3] - 2025-12-18

### Changed

- `os-release` naming strategy adapted

## [2025.12.2] - 2025-12-15

### Added

- Hardware watchdog enabled from initial power-on

### Changed

- Repartition scripts use MBR partition table (Raspberry Pi 3 compatibility)
- Watchdog petting in repartition script

## [2025.12.1] - 2025-12-11

### Added

- Dual-boot updatability with overlayroot and repartitioning
- Developer documentation
- Repartition check and cleanup scripts

### Changed

- Dynamic `/data` mount on `sda`
- Root filesystem mounted via `/dev/root`
- Masked legacy firstboot services and scripts

## [2025.11.4] - 2025-11-14

### Changed

- Brovi modem power cycle on boot
- `uhubctl` update

## [2025.11.3] - 2025-11-13

### Added

- VHF Signals dashboard link

## [2025.11.2] - 2025-11-13

### Added

- `chrony-wait-stop` service for RTC time-sync target handling
- Hotspot activation retry on boot

### Fixed

- Hotspot hostname setting

## [2025.11.1] - 2025-11-04

### Changed

- Network handling refactored
- Vim set as default editor

## [2025.10.5] - 2025-10-29

### Fixed

- Wi-Fi setup broken with WPA2 on older hardware

## [2025.10.4] - 2025-10-22

### Changed

- CI builds run on arm64 runners
- Image file zeroed after build (pimod)
- Default location set to Brandenburger Tor

## [2025.10.3] - 2025-10-21

### Added

- Centralized geolocation via `/etc/geolocation`

### Changed

- `mqttutil` reports `tsconfig` version information

## [2025.10.2] - 2025-10-16

### Added

- Samba file sharing
- Persistent systemd journal
- USB OTG mode on Raspberry Pi 4
- Bluetooth enabled on Raspberry Pi 3 and 4

### Changed

- Reduced image size
- `rfkill` handling aligned with previous behaviour

### Fixed

- `tsconfig` startup and bash variable handling
- Swap and `resize2fs` methods

## [2025.10.1] - 2025-10-15

### Changed

- Upgraded base image to Debian Trixie (Raspberry Pi OS)

## [2025.8.3] - 2025-08-20

### Fixed

- USB drive mount to `/data` uses `nofail` option

## [2025.8.2] - 2025-08-19

### Added

- USB drive mount concept for `/data`

### Changed

- Increased root partition size
- Disabled automatic package updates

## [2025.8.1] - 2025-08-01

### Fixed

- WittyPi 4 bugfixes
- `tsconfig` latitude/longitude handling

## [2025.7.3] - 2025-07-31

### Fixed

- Typo in configuration

## [2025.7.2] - 2025-07-31

### Added

- Non-Huawei LTE modem support
- Hostname distribution initialization

### Changed

- Default CPU governor set to `schedutil`

### Fixed

- WittyPi reboot/shutdown firstboot bug

## [2025.7.1] - 2025-07-23

### Changed

- Filebrowser and `tsconfig` updates

## [2025.6.4] - 2025-06-26

_No user-facing changes._

## [2025.6.3] - 2025-06-24

### Changed

- Replaced sysdweb with `tsconfig` configuration manager

## [2025.6.2] - 2025-06-10

### Fixed

- Re-enabled `raspi-config` for dynamic CPU frequency scaling

## [2025.6.1] - 2025-06-06

### Added

- Firstboot `datafs` creation on initial boot
- GitUI web interface
- Git repositories included in image

### Changed

- Bind mount instead of symlink for data paths
- Updated Caddy and Filebrowser

### Fixed

- `authorized_keys` copy service timeout
- `vedirect_dump` bugfixes

## [2025.3.gh1] - 2025-03-31

### Changed

- GitHub release settings

## [2025.3.3] - 2025-03-31

### Changed

- WittyPi 4 update (ButtonEntry bugfix, system timezone support)

## [2025.3.2] - 2025-03-13

### Added

- Timezone configuration via `cmdline.txt`
- `authorized_keys` copied from boot filesystem

### Changed

- Legacy timezone configuration mechanism removed
- WittyPi power-cut delay increased
- Dotfiles hidden in Filebrowser

## [2025.3.1] - 2025-03-10

### Added

- WittyPi 4 power-cut service

### Changed

- Swap service disabled
- Removed SmartSolar power retrieval

## [2025.2.1] - 2025-02-05

### Changed

- `mqttutil` update

## [2025.1.2] - 2025-01-24

### Changed

- Repository renamed to tsOS-base

## [2025.1.1] - 2025-01-23

### Added

- Country code and NetworkManager configuration

### Changed

- GitHub Actions runners updated to modern Ubuntu

### Fixed

- Re-enabled ifupdown network configuration

## [2024.12.1] - 2024-12-19

### Added

- UART0 enabled on Raspberry Pi 5

### Changed

- Updated Raspberry Pi OS base image
- Removed pimod build dependency from image

## [2024.09.2] - 2024-09-16

### Added

- `vedirect_dump` for reliable Victron VE.Direct readouts

### Fixed

- Error handling in `vedirect_dump`

## [2024.09.1] - 2024-09-16

### Added

- VE.Direct serial readout support

## [2024.07.2] - 2024-07-26

### Changed

- WittyPi support for revision 7 hardware

## [2024.07.1] - 2024-07-08

### Added

- Git-based versioning for releases

### Changed

- Updated Raspberry Pi OS base image

## [2024.05.1] - 2024-05-08

### Changed

- Default reset method for `huaweicheck`

## [2024.04.2] - 2024-04-30

### Fixed

- Reimplemented `chrony-waitsync` (boot issues)

## [2024.04.1] - 2024-04-22

_No user-facing changes._

## [2024.03.3] - 2024-04-22

### Changed

- Protected `resolv.conf` from modification

## [2024.03.2] - 2024-03-12

### Fixed

- WittyPi schedule time-sync race condition
- WittyPi logic bugs
- `mqttutil` now depends on `network-online`

### Changed

- Removed `chrony-waitsync`

## [2024.03.1] - 2024-03-04

### Added

- WittyPi power management support
- WittyPi status querying
- Brovi modem handling refactored

## [2024.02.3] - 2024-02-20

### Changed

- `huaweicheck` uses Huawei API instead of power cycling
- `huaweicheck` timer intervals adjusted

## [2024.02.2] - 2024-02-15

### Changed

- Symlink created for backward compatibility

## [2024.02.1] - 2024-02-15

### Added

- WittyPi compatibility
- `rtl88x2bu` Wi-Fi driver and `wlan1` configuration
- Default configuration files

### Changed

- Audio disabled by default
- Updated Raspberry Pi OS and SmartSolar modules
- WittyPi module updated; Chrony support

## [2024.01.4] - 2024-01-09

### Changed

- CI builds only on tag pushes

### Fixed

- MEMS / Raspberry Pi 4 compatibility

## [2024.01.3] - 2024-01-03

### Added

- Zsh shell

### Removed

- Private SSH keys from image

## [2024.01.2] - 2024-01-02

Initial release of tsOS-base as a stripped-down Raspberry Pi OS image for
field-deployed sensor stations.

### Added

- Base Raspberry Pi OS image built with [pimod](https://github.com/Nature40/pimod)
- GitHub Actions CI for tagged releases (arm64 and armhf)
- Caddy reverse proxy and file server
- sysdweb service management web UI
- `pymqttutil` for MQTT-based system monitoring
- Radio tracking (`pyradiotracking`) with RTL-SDR support
- Huawei / Brovi LTE modem support (`huaweicheck`)
- Victron SmartSolar BLE readout (`pysmartsolar`)
- GPS clock support via `gpsd` and Chrony
- I2S microphone kernel module
- Avahi service discovery
- Hostname configuration via kernel command line
- Hardware watchdog and kernel panic reboot
- Real-time clock support
- Flash script for convenient SD card writing
- `/data` partition for persistent storage
- WireGuard VPN configuration
- uhubctl USB power management
