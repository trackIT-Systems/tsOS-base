# Architecture

## Base System

Built on Raspberry Pi OS Lite (Debian Trixie) using [pimod](https://github.com/Nature40/pimod) to modify the base image.

## Filesystem Layout

### Partition Structure

The system uses GPT partition table (converted from MBR on first boot via initramfs hook). Partition layout:

1. **bootfs** (Partition 1)
   - Type: EFI System Partition (EF00)
   - Filesystem: VFAT
   - Mount: `/boot/firmware` (root-owned, `0755` - readable by everyone, writable by root
     only; see [Security Design](security.md))
   - Contains: Kernel, initramfs, device tree, runtime configs

2. **rootfs** (Partition 2)
   - Type: Linux filesystem (8300)
   - Filesystem: ext4
   - Mount: `/` (read-only base)
   - Size: 6 GiB (fixed)
   - Base OS filesystem, protected by overlayroot

3. **clonefs** (Partition 3)
   - Type: Linux filesystem (8300)
   - Filesystem: ext4, label `clonefs`
   - Mount: `/media/clonefs`
   - Size: 6 GiB (matches rootfs)
   - Reserved for cloning/backup operations

4. **upperfs** (Partition 4)
   - Type: Linux filesystem (8300)
   - Filesystem: ext4, label `upperfs`
   - Mount: Used by overlayroot
   - Size: Up to 16 GiB boundary
   - Stores overlay changes (persistent across reboots)

5. **datafs** (Partition 5, optional)
   - Type: MBR 0x07 (exFAT/NTFS; macOS only mounts exFAT with this type)
   - Filesystem: ExFAT, label `datafs`
   - Mount: `/media/datafs` → `/data` (bind mount)
   - Size: Remaining space (if device > 16 GiB)
   - User data storage, accessible from other OS

### Overlayroot Configuration

Root filesystem is read-only via `overlayroot`:

- **Base layer**: `/` (rootfs partition, read-only)
- **Upper layer**: `LABEL=upperfs` partition (persistent overlay)
- **Configuration**: `/etc/overlayroot.local.conf`
  ```
  overlayroot="device:dev=LABEL=upperfs,recurse=0"
  ```

Runtime changes are written to upperfs overlay and persist across reboots. Base rootfs remains unchanged.

### Mount Points (`/etc/fstab`)

```
proc                    /proc               proc    defaults                                0 0
LABEL=bootfs            /boot/firmware      vfat    defaults,uid=0,gid=0,dmask=0022,fmask=0133  0 2
/dev/root               /                   ext4    defaults,noatime                        0 1
LABEL=datafs            /media/datafs       exfat   defaults,user,umask=000,fmask=111,nofail,x-systemd.device-timeout=5  0 2

# Bind mount for user access
/media/datafs           /data               none    defaults,bind,nofail                    0 0
```

### Without a data volume

Without `datafs` (cards up to 16 GiB) and without a USB drive bound on `/data` ([USB storage](#usb-storage)), `/data` is an empty, root-owned directory of the overlay and `data.mount` fails (its `LABEL=datafs` device times out after 5 s).

- **Observation services** record to `/data` and run only while it is mounted (`RequiresMountsFor=/data`, `BindsTo=data.mount`, and `WantedBy=data.mount` next to `multi-user.target`). These are `envsense` here and the variants' `radiotracking`, `lotekfskd`, `soundscapepipe` and `lightbarrier`. Without a data volume they don't start (`Dependency failed`), so nothing is written into the root overlay; a dependency failure is not a start, so it does not count towards their `StartLimitAction=reboot`.
- **Station services** (`tstelemetry`, `tslocationd`, `smartsolard`, `solarlifed`) run without `/data`: they publish over MQTT, log once that their CSV files can't be written, and write them again once `/data` is writable.

### USB storage

devmon (`devmon.service`, from udevil) detects removable USB drives but runs with `--no-mount`. For every partition it reports it calls [tsos-usb-data](../usr/local/sbin/tsos-usb-data) `attach`, and `detach` when the drive is removed. With `--no-mount`, devmon runs nothing for drives that were there before it started (e.g. at boot), so `devmon.service` pulls in `tsos-usb-data-scan.service`, which attaches them (`tsos-usb-data scan`). A whole disk with a partition table is skipped (its partitions are the drives), and a drive that is already mounted is left alone, so a mounted file system is never checked. Only file systems without problems with many or large files are used:

| File system | What happens |
|---|---|
| exFAT | checked and repaired with `fsck.exfat -y`, mounted, bound on `/data` |
| ext4 | checked and repaired with `e2fsck -p` (a full check after an unclean removal), mounted, bound on `/data`; the root directory is opened to everyone (`0777`), like exFAT's `umask=0000` |
| anything else | **not mounted**: FAT32 (at most 65,534 entries per directory and 4 GiB per file; recording stations reach that within days, [#16](https://github.com/trackIT-Systems/tsOS-base/issues/16)), NTFS (the Pi can't repair it), HFS+/APFS, btrfs, xfs, f2fs, no file system |

A drive that passes is mounted at `/media/<label>` (`nosuid,nodev,noexec,noatime`, for exFAT also the datafs options and `errors=continue`, [#27](https://github.com/trackIT-Systems/tsOS-base/issues/27)). If the check finds errors it can't repair, or the mount fails, the drive is not used. Recordings then continue on `datafs`. With several usable drives, the first one becomes `/data` and the others are only mounted under `/media`.

The state of every drive is in `/run/tsos-usb-data/<name>.json` (`in_use`, `mounted`, `checking`, `unsupported`, `repair_failed`, `mount_failed`, with the fsck result), which tsconfig shows. tsconfig shows a drive that is not used above the `/data` bar of the status page, and can erase it and create one exFAT partition (MBR type 7, label `DATA`) through `tsos-usb-data format`, which only accepts USB disks other than the one the station boots from. devmon then picks up the new partition like a newly plugged drive.

The handover goes through `data.mount`: `tsos-usb-data` stops `data.mount` (which stops the observation services) and bind-mounts the drive on `/data`, which systemd sees as `data.mount` becoming active and starts them again (`WantedBy=data.mount`). When the drive is removed, the unmount stops them (`BindsTo`) and `data.mount` is started again: with `datafs` they come back on it, without it they stay stopped. Files a service had open on the removed drive are cut off. A new observation service needs the same three lines, and must be (re-)enabled for `WantedBy=data.mount` to take effect.

tsflash refuses to run while devmon runs, so a station that flashes other boards needs `devmon.service` disabled.

### Repartitioning

On first boot with `repartition` kernel parameter:
- Converts MBR → GPT partition table
- Resizes rootfs to 6 GiB
- Creates clonefs, upperfs, and datafs partitions
- Formats new partitions (ext4 for clonefs/upperfs, ExFAT for datafs)
- `repartition-cleanup.service` removes boot parameter after completion

### Filesystem Characteristics

- **Root**: Read-only ext4 with overlayroot overlay (persistent)
- **Boot**: Writable VFAT (accessible from other OS)
- **Data**: Writable ExFAT (cross-platform compatibility)
- **Overlay**: ext4 (persistent runtime changes)
- **Clone**: ext4 (backup/clone target)

## Key Components

### Build-Time Packages

Core packages installed via `apt-get`:
- Python 3 + pip
- NetworkManager, wireguard-tools
- mosquitto (MQTT broker)
- chrony (replaces systemd-timesyncd)
- gpsd, gpsd-clients
- caddy (web server)
- FileBrowser Quantum (web file manager)
- overlayroot, udevil
- uhubctl (USB hub per-port power control)

### Custom Services

Python-based services installed from git submodules under `/usr/local/src`:
- `tsconfig` - Configuration service (FastAPI)
- `tsconfig-ble` - Bluetooth Low Energy service
- `tstelemetry` (part of `tsconfig`) - Device health over MQTT (CSV, JSON, CBOR) and into daily CSV files, see [telemetry.md](telemetry.md)
- `tsschedule` - Power scheduling (WittyPi 4, Raspberry Pi 5)
- `pysmartsolar` - Victron SmartSolar readout over BLE (Instant Readout advertisements, optional GATT) and the VE.Direct cable: the `smartsolard` daemon (MQTT as CSV, JSON and CBOR, rate-limited, and daily CSV files; [topics and formats](https://github.com/trackIT-Systems/pysmartsolar/blob/main/docs/outputs.md)) and the `smartsolar` CLI (values, settings, `.vcsf` profiles)
- `pysolarlife` - SolarLife MPPT charge controller readout over BLE: the `solarlifed` daemon (holds one connection; MQTT as CSV, JSON and CBOR, rate-limited, and daily CSV files; [topics and formats](https://github.com/trackIT-Systems/pysolarlife/blob/main/docs/outputs.md)) and the `solarlife` CLI

### Systemd Services

Key enabled services:
- `tsconfig.service`, `tsconfig-ble.service`, `tsos-bluetooth-address.service` (gives the Bluetooth controller an address of its own install before the gateway starts)
- `tstelemetry.service` (runs as `pi`, does not wait for the clock sync; see [time.md](time.md))
- `smartsolar.service` (`smartsolard`, runs as `pi`, starts after `tsos-bluetooth-address.service`)
- `solarlife.service` (`solarlifed`, runs as `pi`, starts after `tsos-bluetooth-address.service`)
- `tsschedule.service` (power management; feeds the checked RTC to chrony, see [time.md](time.md))
- `mosquitto.service` (listens on loopback only: `1883` for local services and `9001` for MQTT over WebSockets, which Caddy serves at `/mqtt` behind the login)
- `caddy.service`, `filebrowser.service`
- `devmon.service` (USB storage for `/data`, see [USB storage](#usb-storage))
- `gpsd.service`
- `chrony-wait.service` (holds `time-sync.target` until chrony has a source: NTP, GNSS or the RTC, without a timeout; see [time.md](time.md))
- `tsos-boot-config.service` (applies a config bundle placed on the boot partition, before `hostname-config.service`; see [Config bundle on the boot partition](#config-bundle-on-the-boot-partition))
- `hostname-config.service`
- `repartition-cleanup.service`

### Hardware Support

- **WittyPi 4**: RTC driver `rtc-pcf85063-wittypi4` and `wittypi4` overlay (RTC, shutdown, SYSUP), prebuilt from the [wittypi4](https://github.com/trackIT-Systems/wittypi4) release
- **GPIO**: I2C enabled, UART0 on GPIO header (Pi5), OTG mode (Pi4)
- **LTE**: Teltonika TRM200 (MeiG SLM770A) via ModemManager plugins from the [modemmanager-meig-asr](https://github.com/trackIT-Systems/modemmanager-meig-asr) release
- **LTE**: Huawei / Brovi E3372 sticks (E3372-325, E3372h-320, E3372h-153) in modem mode via the [modemmanager-e3372](https://github.com/trackIT-Systems/modemmanager-e3372) release (usb_modeswitch configuration and patched ModemManager Huawei plugin)
- **GPS**: gpsd with static location fallback (`/boot/firmware/geolocation`)

## Configuration Points

Runtime configuration via `/boot/firmware/`:
- `cmdline.txt` - Kernel parameters (hostname via `systemd.hostname=`)
- `wireguard.conf` - VPN configuration (symlinked to `/etc/wireguard/`). Without it, `wg-quick@wireguard` is skipped. A change takes effect without a reboot: `wireguard-apply.path` restarts the tunnel when the content differs from the config it was started with
- `mosquitto.d/` - Additional MQTT broker configs
- `geolocation` - Static GPS coordinates

The readout daemons are configured in `/etc` (root-owned, not on the boot partition): `/etc/smartsolar/smartsolar.yml` (`smartsolard`), `/etc/solarlife/solarlife.yml` (`solarlifed`) and `/etc/tsconfig/tstelemetry.yml` (`tstelemetry`).

### Config bundle on the boot partition

A station can be configured without connecting to it: copy a config bundle, the zip tsconfig or ecohub downloads (`<name>_config.zip`), onto the boot partition, e.g. with the SD card in a laptop. At the next boot [tsos-boot-config](../usr/local/sbin/tsos-boot-config) (`tsos-boot-config.service`, only started when a `*_config.zip` is there) applies it:

- If there are several, only the one with the most recent modification time is applied; the others are removed without being applied.
- `tsconfig zip --force --reboot forbid` checks the bundle as a whole: every file is parsed and validated, and nothing is written unless all of them pass, or if it holds a config for a service this device doesn't have. A valid bundle replaces the files on the station, even newer ones.
- The zip is removed afterwards, applied or not (with macOS's `._<name>` file), so it never runs twice. A rejected bundle leaves the unit failed.
- The result, with tsconfig's log, goes to `tsconfig-boot.txt` on the boot partition and to the journal.
- It runs early, as root, before `hostname-config.service`, `userconfig.service` and the network, so the new password, hotspot and WireGuard settings and the services' configs take effect in the same boot. If the bundle changed `cmdline.txt` (hostname, timezone, regulatory domain), which only takes effect with the kernel command line, the station reboots once.

## Network Stack

- **NetworkManager**: Primary network management (replaces systemd-networkd)
- **wpa_supplicant**: WiFi backend
- **WireGuard**: VPN support

### First boot and presets

On the first boot (`/etc/machine-id` is `uninitialized`), systemd applies the unit presets to every unit, and Debian's policy enables whatever no preset names. [10-tsos.preset](../etc/systemd/system-preset/10-tsos.preset) keeps the units disabled that would otherwise come up next to the image's own: `caddy-api.service` (Debian's alternative to `caddy.service`, both bind 80 and 443), `systemd-networkd` (NetworkManager manages the network), `rpi-usb-gadget-ics.service` (it switches `usb0`, the ECM interface of some LTE modems), `nftables.service` and the rsync daemon. A unit the image needs is enabled in the Pifile and is not listed there.

## Security

- Read-only root filesystem
- SSH keys for `pi` are read by sshd from `/boot/firmware/authorized_keys` in place, next to
  `pi`'s own `~/.ssh/authorized_keys` (`root`'s keys are a separate manufacturer-controlled
  file, not sourced from the boot partition)
- `pi`'s default password is seeded as a `userconf` file, applied by `userconfig.service` on
  every boot (replaced script, no `cancel-rename`) - the same mechanism an operator's own
  boot-partition `userconf`/`userconf.txt` goes through
- `pi` has no general sudo (only an explicit restart allowlist); `root`'s password is a
  build-time choice (`TSOS_ROOT_PASSWORD`, unset by default → locked, same as before) - see
  [Security Design](security.md)
- NetworkManager for network security
