# Changelog

All notable changes to tsOS-base are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Calendar Versioning](https://calver.org/) (`YYYY.M.PATCH`).

## [Unreleased]

### Added

- Each release has an SBOM of its image (`tsOS-base-arm64-<tag>.cdx.json`, CycloneDX, made with syft from the rootfs; UPX-packed binaries such as Filebrowser are scanned unpacked), so security scans can check it for known vulnerabilities without the image (#84). Its Debian packages carry the distro `tsos`; scan with `grype --distro debian:13`
- `/usr/lib/tsos/versions.json`: the tsOS release (also the base release of a variant image, which `/etc/os-release` no longer names) and the version and commit of every service in `/usr/local/src`, written by `tsos-write-versions` at the end of the build; variants add theirs. tsconfig's telemetry collector `services` publishes it, and servers write each station's configs for these versions (tsconfig#31). Each release also has it as an asset (`tsOS-base-arm64-<tag>.versions.json`)
- A release build fails if a pinned service (tsconfig, tsschedule) is not a release: its tag must equal `version` in its pyproject.toml and point at the pinned commit (`.github/check-release-tags.py`)
- tsconfig's config schemas (`/usr/local/src/tsconfig/schema`) are installed next to tsconfig

### Changed

- tsflash downloads images to `/data/tsflash/<host>/<URL path>` (e.g. `/data/tsflash/github.com/trackIT-Systems/...`) instead of `~/.cache/tsflash` on the root filesystem: `/etc/environment` sets `PIMOD_CACHE=/data/tsflash` for every login, and `tsconfig.service` reads it for the web shell. `--cache-dir` still overrides it
- tsconfig 2027.0.2, its 2027 series: config schemas by service version (tsconfig#31), the telemetry collector `services`, `lotekfsk.yml` as a config type; `GET /api/configs/` also returns what the station runs (tsOS release and service versions), which ecohub's deploy asks before uploading (ecohub#417)

**This release changes the root/pi privilege model - see [docs/security.md](docs/security.md).
It ships as a reflash boundary: no delta update is published into it, existing devices keep
their previous model and are not patched; every device is reinstalled from scratch.**

### Security

- Security fixes without a full upgrade (#84): the build upgrades only the installed packages for which Debian's security tracker (`debsecan`) knows a fixed vulnerability, taking Raspberry Pi's patched version where it has one; the kernel and firmware stay as shipped. On 2027.0.20 that was dbus, glibc, openssl, shadow, sudo and wpasupplicant; afterwards trivy and grype find no Debian package with an available fix
- Fewer packages (691 → 630 Debian packages): cloud-init (was disabled; `user-data`/`network-config` on the boot partition are not read) with its dependencies, cifs-utils with samba's libraries, man-db and the C development files (`libc6-dev`, `make`, `dpkg-dev`, ...) are removed. A variant that builds C tools installs `build-essential` itself. sudo stays (rpiboot needs it through rpi-eeprom, raspi-utils and raspinfo); `pi` still has no sudo rights
- ecohub can deploy configs to 2027 stations again. tsconfig's operator login refused its version check and bundle upload, which carry no credential, with 401, so a deploy from the server-mode tsconfig never reached the station. These two requests are now allowed without login from the WireGuard server (`172.16.0.1`, `deploy.hosts` in `tsconfig.yml`); `tsconfig.service` states the loopback bind it relies on (`--host 127.0.0.1`). See "Config deployment from ecohub" in [docs/security.md](docs/security.md)
- Operator authentication: tsconfig (web UI, API, web shell) and `/data` over HTTP now require a login with `pi`'s password (PAM, new `etc/pam.d/tsconfig`; Caddy `forward_auth` guards Filebrowser), and the BLE gateway requires an encrypted link plus the same login. Staff can log in to tsconfig, WebDAV and BLE as `root` with root's password if the image was built with `TSOS_ROOT_PASSWORD` (checked through `su`; no extra rights; stricter throttling). Filebrowser now runs as `pi`, no longer authenticates itself (`noauth` off, proxy-header login from Caddy after tsconfig's PAM check) and serves WebDAV at `/data/dav/data/` with HTTP Basic `pi` + the `pi` password (verified by tsconfig, `/auth/check` accepts Basic only for `/data/dav/`). The hotspot password can be set from a config bundle via `hotspot.nmconnection`. Defaults are unchanged and public (`pi`/`natur`, hotspot `BirdsAndBats`) until a bundle sets real values. See [docs/security.md](docs/security.md)
- `pi` has no sudo at all (removed from `sudo` and `adm`; no sudoers drop-in). Its privileged
  actions use polkit and group membership instead: non-persistent `systemctl` verbs on a fixed
  unit allowlist (`20-tsos-systemctl.rules`; `enable`/`disable`/`mask` stay denied), reboot via
  logind (`21-tsos-reboot.rules`), full NetworkManager control for `netdev` including secrets
  (`10-tsos-netdev.rules`), the full journal via `systemd-journal`, and `pkexec` into the
  root-owned `tsconfig-privileged` wrapper (config write/delete/stat, overlay wipe, GSM field
  removal; `30-tsos-privileged.rules`). `polkitd` and `pkexec` are installed explicitly.
- `pi` can run tsflash without root: it is in the new `tsflash` group, which `70-tsflash.rules` gives USB-attached disks (except one the station booted from) and Raspberry Pis in rpiboot mode. tsflash is deliberately not allowed via sudo or pkexec, as it writes any image to any device. See docs/security.md, "Flashing (tsflash)"
- The BLE gateway (`tsconfig-ble.service`) runs as its own system user `tsconfig-ble` in `shadow` instead of `pi`, for tsconfig's new BLE hash login (`{"hash": "$6$..."}` logs in as `pi` with pi's hash from the applied bundle's `userconf.txt`). `pi` stays out of `shadow`. pi's hash is now a BLE credential: treat bundles with `userconf.txt` as secrets. See docs/security.md, "BLE"
- `chrony.service` is on the polkit unit allowlist (`20-tsos-systemctl.rules`), so the restart `tsconfig` offers for it works for `pi` instead of failing
- `NetworkManager.service` is on the polkit unit allowlist (`20-tsos-systemctl.rules`), so the start/stop/restart `tsconfig` offers for it on the network page works for `pi` instead of failing with "Interactive authentication required" (#52). Stopping it cuts off a station that is only reachable over the network
- `ssh.service`, `ModemManager.service`, `bluetooth.service` and `wificheck.service` are on the polkit unit allowlist (`20-tsos-systemctl.rules`), so the start/stop/restart `tsconfig` offers for them (ssh on the settings and SSH keys pages, all on the status page) works for `pi` instead of failing with "Interactive authentication required". Stopping ssh ends SSH access, and stopping bluetooth takes down the BLE gateway (`tsconfig-ble`), until the service is started again or the station reboots
- The polkit unit allowlist (`20-tsos-systemctl.rules`) lists only tsOS-base's units: `radiotracking.service` and `soundscapepipe.service` are gone from it. Each variant allows its own units in a drop-in in its repository (`25-tsos-<variant>-systemctl.rules`, in tsOS-vhf, tsOS-audio and tsOS-fsk); a variant image built on this release without its drop-in cannot restart its service as `pi`
- `root` is reachable via SSH with a manufacturer key (`root/.ssh/authorized_keys`, baked in,
  independent of the boot partition). The boot partition's `authorized_keys` applies to `pi`
  only, and sshd reads it in place (`Match User pi` in `20-tsos-authorized-keys.conf`) instead of
  `copy-authorized-keys` copying it to `~/.ssh/authorized_keys2`: a key removed from the boot
  partition stops working at the next login, and `.ssh/authorized_keys2` is no longer read for
  any user. `root` gets a password only if the image is built with `TSOS_ROOT_PASSWORD` (otherwise
  `passwd -l`); it then also works for `su`, the staff login and SSH (root password SSH is
  enabled only in that case, `PermitRootLogin prohibit-password` otherwise).
- `/boot/firmware` is now root-owned (`0755`) instead of world-writable, and no longer
  bind-mounted to `/media/boot`; `/usr/local/src` is now `root:root` instead of `pi:pi`.
  `tsconfig.service` runs as `pi` and writes root-owned configuration through
  `tsconfig-privileged`, which re-validates it (WireGuard hook directives are rejected). The
  service allowlist is no longer read from the operator-writable `tsconfig.yml`.
- `pi`'s password comes from `userconf.txt` (default `natur`), applied by `userconfig.service` on every boot, so a config bundle can change it at any time (upstream disabled the unit after the first file via `cancel-rename`). `userconf-service` is replaced by a short script that applies `pi:<hash>` itself: no rename, no dialog, shell stays zsh.
- The password hashes written at build time (`pi`'s default `natur`, `root` from `TSOS_ROOT_PASSWORD`) use fixed salts (`tsOSusersalt0000`, `tsOSrootsalt0000`), so the same password gives the same hash on every build.
- Optional HTTPS: Caddy also serves the site on `:443` with certificates from its own per-device local CA (`tls internal`) for the hostname, `<hostname>.local`, `localhost` and `169.254.0.1`; clients connecting by IP get the `.local` certificate. Plain HTTP on `:80` stays and is not redirected. Logins over HTTPS get a `Secure` session cookie. See [docs/security.md](docs/security.md), "HTTPS (optional)"
- Samba is removed entirely (package, `smb.conf`, `smbd` service). It previously shared `/data` to
  any guest on the network (and, in earlier releases, all of `/media`, which included the boot
  partition and a read-only root filesystem mount). `/data` is reached over HTTP (`/data/`, login
  required) or SSH/SFTP as `pi`.
- `filebrowser` and `envsense` run with `ProtectSystem=strict` sandboxing instead of unsandboxed
  root (`envsense` as a `DynamicUser`; `filebrowser` as `pi`, see the operator authentication entry).
- `tsupdate` only accepts update sources from the `trackIT-Systems` GitHub org (enforced in
  code), and verifies cached/downloaded files against the GitHub API's asset digest instead of
  trusting the (world-writable) download cache by name.
- The web shell execs the operator's own login shell directly instead of `su`-ing to a
  separately configurable user.

- `mqttutil` is replaced by `tstelemetry` (see Changed). mqttutil evaluated the Python expressions in `/boot/firmware/mqttutil.conf` and imported the modules it listed, so whoever could write that file (on the card, through a bundle, or in tsconfig's Reporting tab) ran code as `pi`. Its successor's settings, `/etc/tsconfig/tstelemetry.yml`, hold data only and are root-owned build-time data

### Fixed

- The station WiFi connects to WPA2/WPA3 networks again on the Raspberry Pi 4. The WiFi driver chose WPA3 (SAE), whose authentication timed out on some access points; NetworkManager then gave up with "Secrets were required, but not provided", although the password was right. brcmfmac no longer offers SAE (`etc/modprobe.d/rpi-brcmfmac.conf`), so stations use WPA2-PSK; WPA3-only networks can no longer be joined (#85)
- The hotspot is WPA2-only on stations updated in place, too. `hostname.sh` sets the SSID with `sed -i` at every boot, which copies `hotspot.nmconnection` into the overlay's upper layer; on a station that ran an image from before the WPA2-only profile, that copy kept `proto=rsn;wpa;` and hid the image's profile, so the hotspot stayed in WPA/WPA2 mixed mode and iPhones could not join. The dispatcher script `90-hotspot-wpa2` now also drops WPA1 in the running access point; the profile file and the hotspot password stay as they are ([#83](https://github.com/trackIT-Systems/tsOS-base/issues/83))
- Bluetooth is unblocked (rfkill) before bluetoothd starts (drop-in `bluetooth.service.d/tsos-unblock.conf`). systemd-rfkill restores a saved soft block at every boot, so a station whose Bluetooth was blocked once kept it off for good, without the BLE gateway or the solar readout (seen on 2026.12.4, fixed there in 2026.12.5)
- `envsense.service` starts only when `/boot/firmware/envsense.yml` exists. An update in place does not touch the boot partition, so a station updated from a release without envsense has no config; `envsensed` exited and was restarted every 5 seconds, forever. On such a station envsense stays off until a config is placed there (forward-port of 2026.12.5)
- tsconfig 2026.12.3: the BLE gateway stays up while the Bluetooth adapter cannot be powered (blocked by rfkill), instead of being restarted by the systemd watchdog every 2 minutes (forward-port of 2026.12.5)
- tsconfig 2026.12.2: hostname, timezone and regulatory domain changes on a station with boot slots are written to the active slot's `cmdline.txt`, which the firmware reads, instead of the unused top-level one ([#68](https://github.com/trackIT-Systems/tsOS-base/issues/68)). Saving the soundscapepipe settings keeps the keys the page doesn't edit (`confidence`, `pre_s`, `lat`/`lon`, …) instead of deleting them ([tsconfig#24](https://github.com/trackIT-Systems/tsconfig/issues/24)). tstelemetry sends a journal message that keeps repeating about 8 times a day instead of twice every 10 minutes, and `journal.ignore` in `tstelemetry.yml` drops known noise, counted as `ignored` in `journalstats` ([tsconfig#26](https://github.com/trackIT-Systems/tsconfig/issues/26), [docs/logging.md](docs/logging.md#limits)). Server mode refuses requests without OIDC instead of letting them through, and its login was hardened ([tsconfig#19](https://github.com/trackIT-Systems/tsconfig/issues/19))
- A Raspberry Pi 5 no longer shuts down right after a boot that follows a brownout, even inside a scheduled window: `tsscheduled` took the boot diagnostics about the previous run (`under_voltage`) for a shutdown request. Scheduled shutdowns happen on time instead of up to 60 s late, which could make the following wake alarm fire before the station was down (tsschedule [#1](https://github.com/trackIT-Systems/tsschedule/issues/1), [#2](https://github.com/trackIT-Systems/tsschedule/issues/2))
- A station whose boot fails after systemd took over the watchdog now reboots instead of waiting for someone on the console. Emergency and rescue mode (e.g. a corrupt `upperfs` or a failing `fsck`) offer a console login for 5 minutes, which only works on images with a root password, and then reboot (`tsos-emergency`). An early boot that hangs for 15 minutes reboots (`JobTimeoutSec` on `basic.target`), and a crashed PID 1 reboots at once (`CrashReboot=yes`). A persistent cause becomes a reboot loop of about 5 minutes per cycle ([docs/watchdog.md](docs/watchdog.md), [#47](https://github.com/trackIT-Systems/tsOS-base/issues/47))
- `wg-quick@wireguard` no longer fails at every boot on a station without `/boot/firmware/wireguard.conf`: it is skipped (`ConditionPathExists`, drop-in `wg-quick@.service.d/tsos.conf`). A changed, new or removed `wireguard.conf` now takes effect without a reboot: `wireguard-apply.path` restarts the tunnel, but only when the content differs from the config it was started with, so rewriting the same file (e.g. a bundle deploy over the tunnel) doesn't cut the connection ([#40](https://github.com/trackIT-Systems/tsOS-base/issues/40))
- The first boot's repartition cleanup removes `repartition` from the boot slots' `cmdline.txt` and runs only while the kernel command line has it; tsupdate starts after it
- Full-screen programs in tsconfig's web shell (e.g. `tsflash tui`) no longer wrap every line until the browser window is resized: the shell told the station a terminal one column wider than it showed
- `smartsolard` and `solarlifed` no longer crash-loop on a station without a writable `/data` (no `datafs`, which `repartition` only creates on cards over 16 GiB, and no USB disk): they created their CSV directory at startup and exited with `Cannot continue: [Errno 13] Permission denied: '/data/<host>'`, so MQTT got no readings either. They now keep running, publish over MQTT, log once that the CSV files can't be written, and write them again once `/data` is writable (`pysmartsolar` 1.3.1, `pysolarlife` 1.1.1)
- ModemManager no longer logs `checking if connected failed: PDP context not found in the known contexts list` every 5 s while an E3372-325 is connected, and reads its real signal quality instead of 0%: the stick's second AT port replies without the leading `<CR><LF>`, and ModemManager dropped those replies as command echo. Fixed in the Huawei plugin of [`modemmanager-e3372`](https://github.com/trackIT-Systems/modemmanager-e3372) 1.24.0-3 (patch 0005) ([#51](https://github.com/trackIT-Systems/tsOS-base/issues/51))
- The kernel no longer logs `Bluetooth: hci0: Opcode 0x2005 failed: -16` (err) about every 10 s, and a SmartSolar is seen with the hotspot up. `smartsolard` and `solarlifed` scanned actively; for each scan the kernel set a random address, which the controller refuses while `tsconfig-ble` advertises, and BlueZ reports a connectable advertisement during an active scan only with its scan response, which does not arrive while the hotspot is up. They now scan passively: `bluetoothd` runs with `--experimental` (new drop-in `bluetooth.service.d/tsos-experimental.conf`) for `AdvertisementMonitor1`, which adds no other D-Bus interface on BlueZ 5.82 ([#50](https://github.com/trackIT-Systems/tsOS-base/issues/50)). bleak reports an advertisement in a passive scan only when its data changes, so both daemons patch bleak's advertisement monitor at runtime to report every advertisement (a SmartSolar with Instant Readout off and a SolarLife always send the same bytes); without BlueZ's experimental interfaces or the bleak internals this needs, they scan actively. The `pysmartsolar` update also brings reading chargers with Instant Readout off over GATT ([pysmartsolar#5](https://github.com/trackIT-Systems/pysmartsolar/issues/5)) and the fix for the retry delay that overflowed after 1024 attempts ([pysmartsolar#4](https://github.com/trackIT-Systems/pysmartsolar/issues/4))
- A station without supported power management hardware (no WittyPi 4, not a Pi 5) no longer logs `No supported power management hardware detected` and `tsschedule.service: Failed with result 'exit-code'` every 5 minutes: `tsschedule.service` does not restart on `tsscheduled`'s exit code 2 and counts it as a clean exit (`RestartPreventExitStatus=2`, `SuccessExitStatus=2`). The error is logged once per boot. Other failures, such as an unreachable WittyPi (exit code 1), are still retried every 5 minutes
- A station that runs out of memory recovers instead of thrashing for hours: `systemd-oomd` (new, with `psi=1` in `cmdline.txt`) kills the unit in `system.slice` or `user.slice` whose memory pressure stays above 60% for 20 s, and systemd restarts it. Before, without swap, the kernel kept re-reading evicted program code from the SD card until an allocation failed outright, and the station stopped answering while PID 1 kept feeding the watchdog ([docs/memory.md](docs/memory.md))
- A station whose storage stops answering now reboots (`hung_task_panic=1`, `sysctl.kernel.hung_task_timeout_secs=300` in `cmdline.txt`). Before, a locked-up SD card blocked every process that touched the filesystem while PID 1 kept feeding the watchdog, and the kernel only logged `blocked for more than 120 seconds`. An RCU stall (a CPU stuck in a driver) also panics now (`sysctl.kernel.panic_on_rcu_stall=1`); both then reboot through `panic=10`
- A kernel oops now reboots the station (`oops=panic` in `cmdline.txt`, then `panic=10`). Before, an oops only killed the faulting process: a station whose kernel oopsed on every `execve` stayed hung with the watchdog still fed by systemd until it was power-cycled ([tsOS-audio#17](https://github.com/trackIT-Systems/tsOS-audio/issues/17))
- `hostname-config.service` runs at boot again, so a station is named `tsos-<variant>-<serial>` instead of keeping `tsos-default-name` (NetworkManager then reset it to `raspberrypi`). Since 2026.9.1 it was installed into `network-pre.target`, a passive target nothing on the image pulls in, so the unit never started; it is now wanted by `sysinit.target` and keeps its ordering before `network-pre.target`, NetworkManager and Avahi
- The first boot no longer enables units next to the image's own: systemd applies the presets to every unit when `/etc/machine-id` is `uninitialized`, and Debian's policy enabled `caddy-api.service` (a second Caddy on 80 and 443, serving an old autosaved config whenever it started before `caddy.service`), `systemd-networkd`, `rpi-usb-gadget-ics.service` (switches `usb0`, the ECM interface of some LTE modems), `nftables.service` and the rsync daemon. `etc/systemd/system-preset/10-tsos.preset` keeps them disabled
- gpsd runs on stations with an LTE modem: `80-tslocation-gnss.rules` ran `gpsdctl add` from udev before `gpsd.socket` existed, so `gpsdctl` started a gpsd of its own that took port 2947 (`gpsd.socket` and `gpsd.service` failed) and was killed with the udev worker, leaving no gpsd at all. The rule now starts `tsos-gpsd-add@.service`, which is ordered after `gpsd.socket`. gpsd runs read-only (`-b` in `/etc/default/gpsd`): its probes blocked on a Quectel EG21-G's NMEA port while the GNSS is off, and with them all of gpsd. tslocationd and chrony's GNSS source depend on it
- tsconfig no longer answers some requests through Caddy with 502 (`connection reset by peer`): uvicorn closed idle keep-alive connections after 5 s while Caddy reused them for up to 2 minutes. `tsconfig.service` runs uvicorn with `--timeout-keep-alive 300`, so Caddy always closes them first
- A device that rejoins the hotspot gets an address within seconds instead of after minutes. It asks to keep the address it had before; the hotspot's dnsmasq ignored such requests without logging them when it had no lease for the device (lease expired after 1 h, lost in a power cut, or a reinstalled station), and the device only asked for a new address after its own timeout (a Mac took over 2 minutes). dnsmasq now runs with `dhcp-authoritative` (new `etc/NetworkManager/dnsmasq-shared.d/10-tsos-dhcp-authoritative.conf`) and answers them right away
- `envsense.service` no longer restarts forever on boards without the configured onboard source (e.g. `rpi_rp1` off a Raspberry Pi 5). The default `boot/firmware/envsense.yml` configures no sensors, since `tstelemetry` already records SoC, RP1 and PMIC temperatures, and `envsensed` (pyenvsense) now exits with status 0 when no sensors are configured. Add external SHT3x / SHT4x sensors to the file to use it
- `tstelemetry` collects `thermal`, `pmic`, `throttled`, `clocks`, `voltages` and `network` again: its sandbox allows `/dev/vcio_gencmd` (vcgencmd reads the firmware there since 0.4; `/dev/vcio` is root's) and `AF_NETLINK` (to list the network interfaces)
- Failed logins (web, WebDAV, BLE) no longer log the user name unless it is `pi` or `root`, so a password typed into the user name field does not reach the journal or MQTT; the OIDC logout no longer logs the session ID
- Explicitly install `modemmanager` (no longer pulled in by default on Trixie) ([#33](https://github.com/trackIT-Systems/tsOS-base/issues/33))
- Hotspot is WPA2-only again (`proto=rsn`, was WPA/WPA2 mixed mode, flagged as insecure by macOS and refused by some Android clients). A NetworkManager dispatcher script (`90-hotspot-wpa2`) drops the `WPA-PSK-SHA256` key management NetworkManager adds without PMF, which firmware without PMF support (Raspberry Pi 3 B) cannot advertise. It restarts the access point twice, because the Raspberry Pi 4 firmware (BCM4345/6) advertises the security settings of the previous start, so after a single restart clients still chose `WPA-PSK-SHA256` and were rejected as if the password were wrong ([#17](https://github.com/trackIT-Systems/tsOS-base/issues/17), [#19](https://github.com/trackIT-Systems/tsOS-base/issues/19))

### Changed

- The 2027 codename is **Cnephaeus** (`VERSION_CODENAME` in `/etc/os-release`), the next bat genus after Barbastella (2026) ([#46](https://github.com/trackIT-Systems/tsOS-base/issues/46))
- Filebrowser Quantum 2.1.0 (was 1.5.6); v1 gets no more fixes. v2 uses a new configuration layout (`http` section, `trustProxyHeaders` limited to loopback, file permissions per source) and an SQLite database, `/var/lib/filebrowser/filebrowser.sqlite`. The v1 database is not migrated, as it only held the proxy-created `pi` user; on stations updated in place `filebrowser.service` deletes it. Login, WebDAV and the permissions stay the same. The web UI now opens folders with a single click and shows a list, newest first (the new `tsos-filebrowser-defaults` sets the order once); pi can change all three in the web UI ([#80](https://github.com/trackIT-Systems/tsOS-base/issues/80))
- Versions of the bundled Python packages come from their `pyproject.toml` only, so `--version` and the version in telemetry match the release: `tsupdate --version` reports 2026.7.1 instead of 2025.12.1, and pyenvsense (`envsensed`) switches from CalVer to SemVer as 0.1.0. tsflash 0.8.1 ([changelog](https://github.com/trackIT-Systems/tsflash/blob/v0.8.1/CHANGELOG.md)): the TUI resumes with the last image and port from `.tsflash.yml` (`--setup` shows the setup screen), on Linux it pairs USB 2.0/3.0 ports through the kernel's peer links, and with a block map (`IMAGE.bmap`) it writes only the blocks that hold data
- USB drives are only used for `/data` when their file system copes with many and large files: exFAT and ext4. Each is checked and repaired before it is mounted (`fsck.exfat -y`, `e2fsck -p`); a drive with errors that can't be repaired is not used and recordings continue on `datafs`. FAT32, NTFS and other file systems are no longer mounted: on FAT32, recording stations ran into its limit of 65,534 entries per directory within days, and every write failed from then on ([#16](https://github.com/trackIT-Systems/tsOS-base/issues/16)). devmon now only detects drives (`--no-mount`); [tsos-usb-data](usr/local/sbin/tsos-usb-data) checks, mounts and binds them, writes their state to `/run/tsos-usb-data/` for tsconfig, which lists the drives on its status page and offers to format an unused one as exFAT ([docs/architecture.md](docs/architecture.md#usb-storage), [#79](https://github.com/trackIT-Systems/tsOS-base/issues/79))
- tsupdate 2026.12.1 (boot slots; a new slot gets the release's kernel command line, kept by `tsupdate slot export` in `/usr/lib/tsos/boot-slot/cmdline.txt`; `.tar.xz` update files; the update into 2027 only from stable releases), tsconfig 7d69dec (writes the active slot's `cmdline.txt`), scheduleparse 2026.10.3 (tsupdate rejects unparseable maintenance window times)
- tsflash 0.3.0 ([changelog](https://github.com/trackIT-Systems/tsflash/blob/v0.3.0/CHANGELOG.md)): requires Python 3.13, TUI setup screen to pick an image and ports, `tsflash usb` shows ports as an annotated tree, quitting the TUI needs `q` or `Ctrl+C` twice, the disk holding the running system is never flashed. Progress bars use rich, so `python3-tqdm` is no longer installed
- `envsense` runs only while `/data` is mounted, like the variants' observation services: it starts when the data volume appears (`datafs`, or a USB disk that devmon bind-mounts) and stops when it goes away (`BindsTo=data.mount`, `WantedBy=data.mount`). The station services (tstelemetry, tslocationd, smartsolard, solarlifed) keep running without it and publish over MQTT. See [docs/architecture.md](docs/architecture.md#without-a-data-volume)
- Python daemons (tsconfig and its daemons, tsscheduled, tsupdate, smartsolard, solarlifed, envsensed) log to the journal through `python3-systemd`'s `JournalHandler`, now installed in the image, instead of their own copy of the native protocol. The fields are the same (`PRIORITY`, `SYSLOG_IDENTIFIER`, `CODE_FILE`/`CODE_LINE`/`CODE_FUNC`), plus `LOGGER`, `THREAD_NAME`, `PROCESS_NAME`, `CODE_ARGS` and, with a traceback, `EXCEPTION_TEXT`. Messages over 32 KiB are no longer cut. The variants' daemons (radiotracking, soundscapepipe, aftester, gm90ip, lightbarrier, lotekfskd) use the same handler from their next build on this image; on an older base they log plain stderr lines ([#44](https://github.com/trackIT-Systems/tsOS-base/issues/44))
- Mosquitto keeps more of the bridge's queue through outages and power cuts: it saves its database every 5 minutes instead of every 30 minutes (`autosave_interval 300`), so a power cut loses at most 5 minutes of queued messages, queues up to 100000 QoS 1 messages per client, also the bridge's outgoing queue (`max_queued_messages 100000`, was 1000; `max_queued_bytes` 32 MiB, was unlimited), and has up to 100 messages in flight (`max_inflight_messages`, was 20), so the bridge drains its queue faster over LTE. A full queue is a database of about 26 MB. QoS 0 health messages are still not queued, by design. What is kept, the settings a bridge needs and the topic lines per variant: [docs/mqtt.md](docs/mqtt.md) ([#45](https://github.com/trackIT-Systems/tsOS-base/issues/45))
- An unreadable Mosquitto database no longer keeps the broker down: when `mosquitto.service` fails because it cannot open `mosquitto.db`, `tsos-mosquitto-db-recover.service` (its `OnFailure=`) moves the database aside and starts Mosquitto again. Other failures are left alone ([#45](https://github.com/trackIT-Systems/tsOS-base/issues/45))
- `envsense.service` starts only once the clock is trusted (`Requires=`/`After=time-sync.target`), like the variants' observation services. New [docs/time.md](docs/time.md): trusted sources (NTP, GNSS, the RTC checked by `tsscheduled`), the `time-sync.target` gate, and which services start at boot (station services) or wait for it (observation services, no spooling)
- One definition of a trusted clock: chrony has a source. The RTC becomes one of chrony's sources: once `tsscheduled` has checked it (now also the PCF85063's oscillator-stop flag), it feeds samples to chrony's SOCK reference clock (`refid RTC`, new [etc/chrony/conf.d/rtc.conf](etc/chrony/conf.d/rtc.conf)), ranked behind NTP and GNSS. `time-sync.target`, the kernel's clock state and every service's check follow chrony alone, so a WittyPi station without network and GNSS counts as synced for its station services too. `tsschedule.service` starts after `chrony.service` ([#43](https://github.com/trackIT-Systems/tsOS-base/issues/43), [docs/time.md](docs/time.md))
- **Breaking for consumers:** station services (tstelemetry, smartsolard, solarlifed, tslocationd) publish over MQTT without `time` and `synced`, QoS 0, and retain nothing: a reading that arrives is current, and the server stamps it on arrival (Telegraf's default). Only tslocationd's GNSS fixes and track points keep their GNSS `time`, and forwarded journal entries keep `time` and `synced`. Their daily CSV files have `time` first and only get readings once the clock is trusted; there is no spool, no re-timing and no `_unsynced_` files. See [docs/time.md](docs/time.md#station-services) and [docs/mqtt.md](docs/mqtt.md#retained-messages)
- `envsense` publishes with QoS 1 (`boot/firmware/envsense.yml`), like the other observation services, so the bridge queues its readings during an outage
- tsconfig logins survive a restart of tsconfig: `tsconfig.service` keeps the session signing key in its runtime directory `/run/tsconfig` (tmpfs, 0700), so only a reboot logs everyone out
- `/etc/geolocation` points to `/run/tslocation/geolocation`, the effective position written by `tslocationd`, instead of `/boot/firmware/geolocation`. It is the configured position unless a `mobile` station has a current fix, or there is no configured one. `tsschedule.service` starts after `tslocation.service`, so it finds the file
- Services log to the journal per the logging convention: tsconfig, tsconfig-ble, tstelemetry, smartsolard, solarlifed, envsensed, tsscheduled and tsupdated write their priority and source location to the journal (`journalctl -p warning` works; before, every line was stored as info). Units started through `/usr/bin/env` or `python3` set `SyslogIdentifier=` (they logged as `env`/`python3`). All run at WARNING by default: `-v` is dropped from `tsschedule.service` and `tsconfig-ble.service`, `LOG_LEVEL=INFO` from `tsconfig.service`, and smartsolar and solarlife ship `log_level: WARNING`
- `tsupdate` reports failures as transient (offline, timeouts, GitHub 5xx and rate limit: WARNING once), configuration (repository, access, URLs, maintenance window: ERROR) or other errors, logged once per stage until they work again; an offline station no longer logs an ERROR on every check. The `tsupdate` CLI exits 75 for transient and 78 for configuration errors
- **Breaking for consumers:** `smartsolard` and `solarlifed` publish every reading as CSV, JSON and CBOR with fixed columns (`device`, then the values under their names, no display texts with units, no time: the receiver stamps a reading on arrival), nothing retained and no `state` topic, at most one reading per device every 300 s over MQTT (`mqtt.publish_interval_s`), and write one CSV file per day with `time` first, only once the clock is trusted. smartsolar no longer says which source a reading came from; solarlife readings are on `{host}/solarlife/{mac}/{block}/{fmt}`. Topics and columns: [pysmartsolar](https://github.com/trackIT-Systems/pysmartsolar/blob/main/docs/outputs.md), [pysolarlife](https://github.com/trackIT-Systems/pysolarlife/blob/main/docs/outputs.md)
- **Breaking for consumers:** system telemetry comes from `tstelemetry.service` (part of tsconfig) instead of `mqttutil.service`. The topics `{host}/mqttutil/<task>` are replaced by `{host}/tsconfig/<collector>/{csv,json,cbor}`, and the payloads changed: every format carries the same columns, without a time (the receiver stamps a reading on arrival); CBOR is a list in column order. Nothing is retained, and there is no online/offline topic. Bridges must forward the new topics (e.g. `topic +/tsconfig/+/cbor out 1`). Files go to `/data/<host>/tsconfig/<collector>/<host>_<YYYY-MM-DD>_<collector>.csv`, one per day with `time` first, instead of `/data/<task>.jsonl` (existing JSONL files are left alone). Every mqttutil task has a collector; `rp1` now finds its sensor by name (it read `hwmon2`, which is a different sensor on some boards), and WittyPi readings are skipped on stations without the board instead of logging a traceback every minute. Telemetry starts before the clock is trusted; its files only get readings from then on. The new `timesync` collector reports chrony's source (`none`, `rtc`, `ntp`, `gnss`), error bound and the station's clock. Topic and column reference and the old-to-new mapping: [docs/telemetry.md](docs/telemetry.md)
- `/boot/firmware/mqttutil.conf` is gone. Telemetry is not operator configuration any more: `/etc/tsconfig/tstelemetry.yml` (collectors on/off and intervals) is installed from tsconfig's `configs/tstelemetry.yml`, like `tsconfig.yml`. Config bundles that still contain `mqttutil.conf` are accepted; the file is skipped
- `vcgencmd` 0.5.0 reads firmware telemetry through the mailbox device `/dev/vcio_gencmd` instead of running the `vcgencmd` binary for every value; readings and API are unchanged. Config keys asked for by name are also found at their default value
- `smartsolar.yml` and `solarlife.yml` moved from the boot partition to `/etc/smartsolar/` and `/etc/solarlife/` (the daemons' new default config paths); they are root-owned build-time config, not something to edit on the SD card.
- tsconfig's own `tsconfig.yml` (services list, feature flags) is installed to `/etc/tsconfig/tsconfig.yml` instead of the boot partition: it is build-time data that nothing edits at runtime, and it is no longer changeable by mounting the SD card.
- Release files (gitui, FileBrowser Quantum, the WittyPi modules and the ModemManager plugin packages) are downloaded by pimod's `INSTALL` on the build host instead of `curl`/`wget` in the image, so the image carries no download leftovers (`~/.wget-hsts`, `wget-log`).
- `50-vedirect.rules` also matches the FTDI FT230X (`0403:6015`) next to the FT232R, and names every such adapter `/dev/ttyUSBvd<n>` after its `ttyUSB<n>` (`smartsolard` follows the first match, `serial.port: /dev/ttyUSBvd*`), and tells **ModemManager to ignore** these adapters (`ID_MM_DEVICE_IGNORE`, `ID_MM_PORT_IGNORE`): it used to probe the port with AT commands, which are garbage on a VE.Direct line. The chip is generic (the cable it was written for shows up as manufacturer "FTDI", product "USB <-> Serial", no serial number), so the rule matches the chip, not Victron
- The VE.Direct readout no longer runs from `mqttutil` (`vedirect_dump`, once a minute, one reader at a time on the port): `smartsolard` reads the cable itself. **Breaking for consumers:** the MQTT topic `{host}/mqttutil/vedirect` and `/data/<host>/mqttutil/vedirect.jsonl` are replaced by the topics and CSV of the new service (see Added). Values are published under fixed column names that differ from `vedirect_dump` (e.g. `battery_voltage`, `pv_power`, `panel_voltage`; yields in kWh; units per column in [pysmartsolar docs/outputs.md](https://github.com/trackIT-Systems/pysmartsolar/blob/main/docs/outputs.md)). The cable is **on by default** in `smartsolar.yml`: without one the port is retried quietly (one log line and event), with one it is used next to Bluetooth
- The SolarLife BLE readout no longer runs from `mqttutil`: it used to scan, connect and disconnect once a minute, which mostly failed while the 2.4 GHz hotspot shared the radio. `solarlifed` keeps one connection open instead. **Breaking for consumers:** the MQTT topic `{host}/mqttutil/solarlife` and the file `/data/<host>/mqttutil/solarlife.jsonl` are replaced by the topics and CSV of the new service (values are published per block under fixed column names, e.g. `battery_voltage`, `solar_panel_power`; units per column in [pysolarlife docs/outputs.md](https://github.com/trackIT-Systems/pysolarlife/blob/main/docs/outputs.md)). The `pysolarlife` Python API (`read_device()`, `MpptClient`) is gone
- `tsconfig-ble.service` no longer `Requires=` tsconfig (`Wants=` instead): restarting tsconfig used to stop and restart the BLE gateway too, dropping every open BLE connection. It is now `Type=notify` with `WatchdogSec=60`, so systemd restarts a gateway that hangs
- Dropped armhf builds; images are arm64 only
- Source trees for application git submodules live under `/usr/local/src` instead of `/home/pi`
- Install `uhubctl` from apt instead of building the git submodule
- Raspberry Pi OS Lite base image updated to 2026-09-15 (Trixie, kernel 6.18)
- Build with pimod v0.12.1 (Docker image, GitHub Action, and pidiff); `ZERO` and `SHRINK` discard free space, so the image file has holes instead of zeros (the image's content is unchanged)
- Local builds keep apt's and pip's downloads and the release files in pimod's cache (pimod's `CACHE` and `INSTALL` from a URL), so a rebuild only downloads what changed. The cache is `~/.cache/pimod` on the host, shared with tsOS-vhf, tsOS-fsk and tsOS-audio. See [docs/build.md](docs/build.md), "Download cache"
- WittyPi RTC driver and overlay installed prebuilt from the `wittypi4` 0.2.0 release (tsschedule no longer ships the kernel driver); the overlay now also provides shutdown (GPIO4) and SYSUP (GPIO17), replacing the `gpio-shutdown` and `gpio-led` overlays. No DKMS or compiler in the image; the `wittypi4` submodule and the unused `i2cdevice` package are dropped
- Updated `tsconfig` (saving configuration no longer deploys automatically; save and deploy are separate actions)
- Replaced File Browser with FileBrowser Quantum v1.5.6-stable (same `/data/files` URLs, no-auth)
- Default `pi` password and zsh login shell are set in the image; `userconfig.service` stays enabled with a patched `userconf-service` so Trixie `userconf-pi` cannot reset the shell to bash
- ~~Passwordless `sudo` for `pi` restored (`raspi-config nonint do_sudo_pass 1`; Trixie disables it by default)~~ - reverted, see Security above
- Huawei / Brovi E3372 LTE sticks (E3372-325, E3372h-320, E3372h-153) run in modem mode instead of HiLink mode: switched by the [`modemmanager-e3372`](https://github.com/trackIT-Systems/modemmanager-e3372) 1.24.0-3 release and connected by ModemManager through the `cellular` profile (`ppp0` on the E3372-325, `wwan0` on the E3372h). The host gets the carrier IP directly instead of `192.168.8.x` behind the stick's NAT
- The `cellular` profile has IPv6 disabled (the E3372-325 ends PPP sessions that negotiate IPv6)
- NetworkManager ignores the ECM interface of the Quectel EC200A (`2c7c:6005`, new `70-quectel-ec200a-nm-unmanaged.rules`): ModemManager connects it over PPP, and DHCP on the ECM interface left a dead default route via the modem's internal router
- Avahi publishes over IPv4 only (`use-ipv6=no`) and only IPv4 addresses (`publish-aaaa-on-ipv4=no`), so an mDNS reflector echoing a stale IPv6 record no longer renames the host to `<host>-2.local` at boot
- `50-vedirect.rules` matches VE.Direct cables by the strings they report instead of every FTDI FT232R/FT230X: Victron's own cable (manufacturer `VictronEnergy BV`, product `VE Direct cable`) and the lookalike (product `USB <-> Serial`). Other FTDI serial devices, such as tsOS-fsk's FSK receivers (stock FT230X, `FT230X Basic UART`), no longer get a `/dev/ttyUSBvd<n>` name, so `smartsolard` no longer opens them, and no longer get the ModemManager ignore; a variant sets that for its own devices in a drop-in. Another cable needs a drop-in in `/etc/udev/rules.d/` ([#42](https://github.com/trackIT-Systems/tsOS-base/issues/42))

### Added

- Releases include a block map of the image (`tsOS-base-arm64-<version>.img.bmap`), so `bmaptool` and tsflash write only the blocks that hold data instead of the whole card
- A config bundle can be applied without connecting to the station: copy the `<name>_config.zip` that tsconfig or ecohub downloads onto the boot partition (e.g. with the SD card in a laptop), and the next boot applies it, checked as a whole like an upload in tsconfig, before the network and the services start. The newest bundle wins, every `*_config.zip` is removed afterwards, and the result is written to `tsconfig-boot.txt` on the boot partition. A bundle that changes `cmdline.txt` (hostname, timezone) makes the station reboot once ([#81](https://github.com/trackIT-Systems/tsOS-base/issues/81), [docs/architecture.md](docs/architecture.md#config-bundle-on-the-boot-partition))
- In-place update from the final 2026 release ([#69](https://github.com/trackIT-Systems/tsOS-base/issues/69)): 2027 keeps its changes in its own upper directory, `/media/root-rw/overlay-2027` (overlayroot `dir=`), so the 2026 upper layer (`overlay/`, with 2026's `/etc/passwd`, `/etc/shadow`, `/etc/ld.so.cache`) can't shadow the 2027 image and stays untouched for a rollback. On the first 2027 boot, `tsos-migrate-2026.service` carries the operator's network settings over from it: station Wi-Fi (SSID, PSK, autoconnect), hotspot password and radio settings, cellular APN and credentials. Nothing else is carried over; telemetry starts with tstelemetry's defaults
- Boot slots ([#38](https://github.com/trackIT-Systems/tsOS-base/issues/38), [#78](https://github.com/trackIT-Systems/tsOS-base/issues/78)): the image boots its kernel set from `/boot/firmware/slot-rootfs/`; `config.txt` is a dispatcher that only selects the slot (`os_prefix`), and the kernel command line is `slot-rootfs/cmdline.txt` (there is no top-level `cmdline.txt` any more). tsupdate builds the inactive partition's slot from that partition with every update, so kernel and root filesystem switch together and a failed tryboot falls back to both. The boot config and own overlays are kept in `/usr/lib/tsos/boot-slot/` (`tsupdate slot export`); variants append to `slot-rootfs/config.txt`. Kernel and initramfs updates rebuild the slot (`z60-tsos-boot-slot` hooks; raspi-firmware's copy to the top level is off)
- Kernel crash logs in `/data`: on a panic or oops, the kernel keeps the end of its log in RAM across the reboot (`ramoops` overlays in `config.txt` for Pi 3, 4 and 5), `systemd-pstore` saves it at the next boot, and the new `tsos-pstore-data.service` moves each record to `/data/<host>/pstore/<host>_<YYYY-MM-DD>_<HHMMSS>_<record>.txt` once the clock is trusted ([docs/watchdog.md](docs/watchdog.md#crash-logs))
- Caddy imports drop-ins from `/etc/caddy/tsos.d/*.caddy` into the shared `(tsos)` site block, so variants add their routes (e.g. tsOS-audio's `/stream.*`) instead of replacing the Caddyfile, and keep later changes to it such as the `/mqtt` route of the live dashboard
- Logging convention, [docs/logging.md](docs/logging.md): every service logs to the journal with its program name (`SYSLOG_IDENTIFIER`), a real priority and the source location in `CODE_FILE`/`CODE_LINE`/`CODE_FUNC`; the default level is WARNING, a working station logs nothing in normal operation, and a failure is logged when it starts, changes and ends, not on every retry ([#31](https://github.com/trackIT-Systems/tsOS-base/issues/31))
- `tstelemetry` publishes journal entries from `info` up as `<host>/tsconfig/journal/<unit>/<level>/{csv,json,cbor}`, limited per level (repeats merged, burst and rate per unit, hourly budget, configurable in `tstelemetry.yml`), plus counts per unit and level as the `journalstats` collector. The bridge chooses what leaves the station, e.g. `topic +/tsconfig/journal/+/err/cbor out 1` ([#31](https://github.com/trackIT-Systems/tsOS-base/issues/31))
- MQTT over WebSockets for tsconfig's live dashboard: Mosquitto has a second loopback listener (`127.0.0.1:9001`, `protocol websockets`) and Caddy serves it at `/mqtt` for logged-in users (`forward_auth` to tsconfig's `/auth/check`, as for Filebrowser). Requests whose `Origin` is not the device itself are refused with 403. The broker has no authentication of its own, so a logged-in user can read and write every topic. The login is only checked when the socket opens, so an open socket stays connected after logout. Mosquitto now declares its loopback listeners (`1883` on `127.0.0.1` and `::1`) explicitly and uses `per_listener_settings`: anonymous access is allowed on those only, and a listener added in `mosquitto.d` keeps Mosquitto's default of refusing anonymous clients. See [docs/security.md](docs/security.md), "MQTT over WebSocket"
- tsconfig's status page shows the charge controller: a Power card for `solarlifed` or `smartsolard`, whichever has readings from the last 5 minutes (`system.power_recent_s`), with a Refresh button for a live read. tsconfig forwards `status`, `cached` and `read` to the daemons' control sockets for logged-in users and refuses every other command, `write` among them. See docs/security.md
- Victron SmartSolar readout as its own service: `smartsolar.service` runs `smartsolard` (`pysmartsolar` 1.3.1), which follows one SmartSolar over the Instant Readout advertisements (works with the hotspot up), GATT and/or the VE.Direct cable, and reports to daily CSV files (`/data/<host>/smartsolar/<host>_<YYYY-MM-DD>_smartsolar.csv`, events in `events/`) and MQTT (`{host}/smartsolar/{serial}/{csv,json,cbor}` and `{host}/smartsolar/events/{csv,json,cbor}`, see Changed). Devices are named by serial number. GATT speaks VE.Smart, VictronConnect's protocol, and is used by default for a charger with Instant Readout disabled (`gatt.fallback: hold`); the cable also reads the registers (settings, history), so both publish the same columns. Configured by `/etc/smartsolar/smartsolar.yml`; the `smartsolar` CLI talks to the daemon over `/run/smartsolar/smartsolar.sock` (values, key, settings, `write`, `.vcsf` profile `diff`/`load`/`save`, over the cable or Bluetooth). It runs as `pi` with a sandbox that leaves USB serial devices visible, starts after `tsos-bluetooth-address.service`, keeps a fetched key in `/var/lib/smartsolar`, and is on the polkit unit allowlist. The Instant Readout key has to be put into `smartsolar.yml` or fetched once with the hotspot off, because a GATT connection mostly fails while the hotspot shares the radio. See [docs/security.md](docs/security.md), "SmartSolar daemon"
- SolarLife MPPT readout as its own service: `solarlife.service` runs `solarlifed` (`pysolarlife` 1.1.1, a rewrite), which holds one BLE connection to the strongest SolarLife controller, polls it and reports to daily CSV files per block (`/data/<host>/solarlife/<block>/<host>_<YYYY-MM-DD>_solarlife-<block>.csv`, events in `events/`) and MQTT (`{host}/solarlife/{mac}/{block}/{csv,json,cbor}` and `{host}/solarlife/events/{csv,json,cbor}`, see Changed). Configured by `/etc/solarlife/solarlife.yml`; the `solarlife` CLI talks to the daemon over `/run/solarlife/solarlife.sock` (cached and live values, writes, reconnect, rescan). It runs as `pi` with a sandbox, starts after `tsos-bluetooth-address.service`, and is on the polkit unit allowlist. See [docs/security.md](docs/security.md), "SolarLife daemon"
- Per-install Bluetooth address (`tsos-bluetooth-address.service`, `/usr/local/sbin/tsos-bluetooth-address`): at every boot, after `bluetoothd` and before `tsconfig-ble`, the controller gets its own vendor prefix plus three random bytes that are stored in `/var/lib/bluetooth/tsos-address`, next to BlueZ's keys. After a reflash (keys gone) the device therefore shows up under a new address and phones pair afresh instead of failing on a stale bond (macOS/iOS: "Peer removed pairing information", fixed only by forgetting the device in the phone's settings). The serial in the advertisement stays the stable identity. The old bond stays on the phone as harmless clutter. The suffix belongs to the SD card and the prefix to the board; a card that is cloned after its first boot gives all clones of one board type the same address
- Teltonika TRM200 (MeiG SLM770A, RNDIS and ECM mode) LTE support: ModemManager plugins installed from the [`modemmanager-meig-asr`](https://github.com/trackIT-Systems/modemmanager-meig-asr) 1.24.0-1 release
- Avahi announces WebDAV (`_webdav._tcp` on 80, TXT `path=/data/dav/data/`, `u=pi`) and SSH/SFTP (`_ssh._tcp`, `_sftp-ssh._tcp`); `_http._tcp` gets TXT `path=/`
- Location service `tslocation.service` (`tslocationd`, part of tsconfig): measured positions next to the configured one. It runs the LTE modem's GNSS through ModemManager's `gps-unmanaged` source and reads the fixes from gpsd. Modes (`/boot/firmware/tslocation.yml`, set by the server, default `stationary`): `stationary` makes a fine fix at boot when there is none or it is older than 7 days, and when the serving cell is one not seen at the position before; a fix more than 50 m from the reference is `deviating`, and three agreeing ones become a proposed reference. `mobile` keeps GNSS on and records a track point every GNSS second, to a file and the `track` topic. `off` reports nothing. In every mode a fix is made for the clock when chrony has had no source for 24 h. Results: `/run/tslocation/location.json`, `<host>/tslocation/{fix,track,state,cell}/{csv,json,cbor}` (nothing retained; only `fix` and `track` carry a time, their GNSS time; bridge line `topic +/tslocation/+/cbor out 1`) and `/data/<host>/tslocation/{fix,track,cell}/`. tsconfig's status page shows the latest fix (a violet dot, refreshed every 10 s) and the state, and has a **Measure with GPS** button for a fine fix at once; `GET /api/location` returns `location.json`. The daemon has a control socket, `/run/tslocation/tslocation.sock` (0660, `pi`), and the new `tslocation` command talks to it: `status`, `fix`, `watch`, `cells`, `config`, and `mode` to switch the mode. The reference `/boot/firmware/geolocation` is never changed by the device. See [docs/location.md](docs/location.md)
- tsconfig's System Settings has a **Location** tab for `tslocation.yml` (mode; everything else in expert mode), also in server mode. `boot/firmware/tslocation.yml` sets only `mode` and lists the other keys as comments, so stations follow the daemon's defaults
- The modem's NMEA port (marked by ModemManager) is added to gpsd by `80-tslocation-gnss.rules`, as `/dev/ttyUSBgnss<n>`
- `pi` may use ModemManager's `Location` and `Device.Control` actions (`40-tsos-modemmanager-location.rules`), so `tslocationd` can switch the GNSS. This also lets `pi` enable, disable or reset the modem and unlock its SIM with `mmcli`. `tslocation.service` is on the polkit unit allowlist. See [docs/security.md](docs/security.md), "Location daemon"

### Removed

- `chrony-wait-stop.path`, `chrony-wait-stop.service` and `/run/systemd/timesync`: `tsscheduled` no longer touches `/run/systemd/timesync/synchronized`, the checked RTC reaches `time-sync.target` through chrony ([#43](https://github.com/trackIT-Systems/tsOS-base/issues/43))
- The retained `state` topics and last wills of tstelemetry (`<host>/tsconfig/state`), smartsolard and solarlifed (`<host>/{smartsolar,solarlife}/state/{json,cbor}`). A station or service that stops shows as missing readings
- `geoclue-2.0`: nothing used it, and its GNSS source would take the modem's NMEA port away from gpsd and chrony. Only the format of `/boot/firmware/geolocation` stays
- The `pymqttutil` submodule and `mqttutil.service` (replaced by `tstelemetry.service`); `python3-schedule`, `python3-pytimeparse` and `python3-dotenv` are no longer installed for it
- The `[vedirect]` task from `boot/firmware/mqttutil.conf` and the `vedirect_dump` submodule with its `vedirect_m8` / `ve_utils` / `gatt` installs (the udev rule `50-vedirect.rules` stays: it creates `/dev/ttyUSBvd0` for `smartsolard`)
- The `[solarlife]` task from `boot/firmware/mqttutil.conf` (`mqttutil` no longer uses BLE). `pysmartsolar` was not part of the mqttutil configuration and stays installed unchanged
- HiLink tooling for the Huawei / Brovi sticks: `huaweicheck` (service and timer), `brovi_switch`, `brovi_startup`, the `40-huawei.rules` udev rules, the `hua0` interface and its `huawei` NetworkManager profile, and the `huawei/*` HiLink web API readouts in `boot/firmware/mqttutil.conf` (`uhubctl` stays installed)
- Avahi no longer announces `_mqtt._tcp`: Mosquitto listens on loopback only unless a `mosquitto.d` listener is added
- `flash.sh`: flash images with [tsflash](https://github.com/trackIT-Systems/tsflash) instead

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
