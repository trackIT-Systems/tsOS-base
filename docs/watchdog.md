# Safe Booting and System Recovery

## Overview

Reliable operation of embedded systems requires protection against various failure modes, including kernel panics, boot process hangs, and application crashes. The Raspberry Pi provides several mechanisms to ensure the system can automatically recover (reboot) when these issues occur.

## Hardware Watchdog

The Raspberry Pi includes a hardware watchdog timer. If this timer is not reset ("pet") periodically by the software, it triggers a hardware reset of the system.

### Hardware Limitations

**Important**: The Raspberry Pi hardware watchdog has a maximum timeout limit of approximately **15 seconds**.

- This is a hard limit of the Broadcom SoC implementation.
- Attempts to configure a longer timeout will be capped at 15 seconds by the hardware.
- Both the bootloader and the kernel driver respect this limit.

## Bootloader Configuration (`config.txt`)

There are two primary ways to configure the watchdog in `/boot/firmware/config.txt`. It is important to understand the difference between them:

### 1. `dtparam=watchdog=on`
- **Function**: Enables the watchdog hardware device tree node.
- **Behavior**: The hardware is made *available* to the Linux kernel. The watchdog is **not** active during the boot process. It only becomes active once the OS (systemd or watchdog daemon) opens the device and starts feeding it.
- **Use Case**: General system monitoring where boot hangs are not a primary concern.
- **Note**: This is enabled by default on Raspberry Pi 3 and newer models running recent Raspberry Pi OS versions. Explicit configuration is primarily needed for older hardware or custom device trees.

### 2. `kernel_watchdog_timeout=10`
- **Function**: Enables the watchdog *in the bootloader* and passes the active timer to the kernel.
- **Behavior**: The bootloader starts the watchdog timer with the specified timeout (e.g., 10 seconds) before loading the kernel. It then updates the kernel command line to tell the kernel that the watchdog is already running.
- **Default**: 0 (Disabled). The watchdog is not started by the bootloader unless this is set to a non-zero value.
- **Use Case**: **High-Reliability**. This protects against hangs *during* the boot process. If the kernel crashes or freezes before userspace starts, the system will reboot.

**Recommendation**: For unattended systems, use `kernel_watchdog_timeout` to ensure coverage during the entire boot sequence.

## Kernel Command Line Parameters

To further harden the system, add the following parameters to `/boot/firmware/cmdline.txt`. These configure how the kernel handles failures and interacts with the watchdog.

### `panic=10`
- **Description**: Panic timeout.
- **Effect**: If a kernel panic occurs (unrecoverable system error), wait 10 seconds and then reboot.
- **Default**: 0 (wait forever), which requires a manual power cycle.

### `oops=panic`
- **Description**: Turn every kernel oops into a panic (`kernel.panic_on_oops=1`; the Raspberry Pi kernel ships with it off).
- **Effect**: Without it, an oops only kills the process that hit it. The kernel keeps running in a broken state, PID 1 keeps feeding the watchdog, and the station hangs until someone power-cycles it. With it, `panic=10` reboots the station 10 seconds after the oops.
- **Background**: [tsOS-audio#17](https://github.com/trackIT-Systems/tsOS-audio/issues/17): one flipped bit in the kernel code made every `execve` oops. Nothing new could start, but systemd kept the watchdog fed.

### `hung_task_panic=1` and `sysctl.kernel.hung_task_timeout_secs=300`
- **Description**: Panic when a task stays in uninterruptible sleep (`D` state) without being scheduled once for `hung_task_timeout_secs` (`kernel.hung_task_panic=1`). The Raspberry Pi kernel has the detector built in (`CONFIG_DETECT_HUNG_TASK=y`, default timeout 120 s) but only logs `task ... blocked for more than ... seconds`.
- **Effect**: Covers storage that stops answering: a locked-up SD card or its controller, a USB drive or a hung exFAT `/data`. Every process that touches the filesystem blocks forever, so no login and no service works, but PID 1 runs from memory and keeps feeding the watchdog. With it, the station panics and `panic=10` reboots it. The kernel checks once per timeout, so it reboots 5 to 10 minutes after the stall.
- **Why 300 s**: a slow card can legitimately block a task for a long time (large `fsync`, discards in `mkfs.ext4` during `repartition`); 300 s is far above that and still recovers within minutes. If `repartition` itself stalls that long, the card is broken and the next boot starts `repartition` again.
- **Note**: `sysctl.<name>=` on the command line sets a sysctl before userspace starts (no `sysctl.d` file needed; parameters other than tsconfig's three are kept when it rewrites `cmdline.txt`).

### `sysctl.kernel.panic_on_rcu_stall=1`
- **Description**: Panic when the kernel detects an RCU stall: a CPU that stays in kernel code without passing a quiescent state for `CONFIG_RCU_CPU_STALL_TIMEOUT` (21 s), typically a driver looping with interrupts or preemption off.
- **Effect**: Without it, the stall is only logged, and the remaining CPUs may keep systemd and the watchdog alive. With it, `panic=10` reboots the station.
- **Not used**: `softlockup_panic=1` would cover the same case on more kernels, but the Raspberry Pi kernels (`rpi-v6`, `-v7`, `-v8`, `-2712`) are built without `CONFIG_SOFTLOCKUP_DETECTOR`, so the parameter has no effect. `panic_on_warn` is too strict: the kernel prints harmless WARNs (e.g. from `vc4`).

### `bcm2835_wdt.nowayout=1`
- **Description**: Watchdog "No Way Out" mode.
- **Effect**: Once the watchdog is started, it cannot be stopped by the application or by closing the device file. If the watchdog daemon crashes or is killed, the watchdog timer will expire and reboot the system.
- **Benefit**: prevents accidental disabling of the watchdog.

### `watchdog.open_timeout=30`
- **Description**: Watchdog open grace period. The watchdog core is built as `watchdog.ko`, so the prefix is `watchdog.`, not `watchdog_core.` (which the kernel silently ignores). Without it, the firmware adds `watchdog.open_timeout=15` itself.
- **Effect**: If the watchdog was started by the bootloader (via `kernel_watchdog_timeout`), this parameter defines how long the kernel waits for userspace (systemd) to open and take over the watchdog device.
- **Default**: 0 (Disabled/Infinite). If 0, the kernel will keep petting the watchdog indefinitely (if the driver supports it) until userspace opens it, or it will stop the watchdog if the driver doesn't support "keep running".
- **Benefit**: Prevents a reboot loop if userspace takes slightly longer to start than the initial hardware timeout allows.

## Systemd Configuration

Once the system is booted, systemd takes over "feeding" the watchdog. tsOS configures this in `/etc/systemd/system.conf.d/50-watchdog.conf`:

```ini
[Manager]
RuntimeWatchdogSec=10
RebootWatchdogSec=30
CrashReboot=yes
```

- **RuntimeWatchdogSec**: How often systemd pets the watchdog. Must be less than the hardware limit (15s).
- **CrashReboot**: Reboot right away when PID 1 crashes. By default a crashed PID 1 freezes; the watchdog would probably catch that too, since PID 1 stops feeding it, but this makes the reboot explicit and immediate.

Drop-ins from `/etc` and `/usr/lib` are applied in filename order, so the number must sort after Raspberry Pi OS's `/usr/lib/systemd/system.conf.d/40-rpi-enable-watchdog.conf` (`RuntimeWatchdogSec=1m`), or that one wins. Check the effective values with `systemd-analyze cat-config systemd/system.conf`.

## Boot hangs after systemd took over the watchdog

Once systemd has opened `/dev/watchdog`, it feeds it in every state, also while the boot is stuck. Two cases are handled:

### Emergency and rescue mode

When a unit that `local-fs.target` or `sysinit.target` needs fails (a corrupt `upperfs`, a failing `fsck`, a required mount), systemd starts `emergency.target`; `rescue.target` is similar. Stock systemd then waits for someone on the console. The drop-ins `emergency.service.d/tsos-reboot.conf` and `rescue.service.d/tsos-reboot.conf` replace that shell with [tsos-emergency](../usr/local/sbin/tsos-emergency):

- It logs `tsOS: emergency mode, rebooting in 300 s unless someone logs in on the console.` to the console and the kernel log.
- **Root locked** (the default image, see [security.md](security.md)): no console login is possible. It waits the 300 s, so the reason stays readable on an attached screen, and reboots.
- **Root password set** at build time: `sulogin -t 300` asks for it on the console. Without input it reboots after 300 s. After a login, leaving the shell reboots as well (to continue the boot instead, run `systemctl default` in the shell).

A persistent cause therefore turns the hang into a reboot loop with about 5 minutes per cycle. That is deliberate: the station shows up briefly on every boot, and its reboots are visible in the monitoring.

### Boot deadline

`basic.target.d/tsos-deadline.conf` sets `JobTimeoutSec=15min` and `JobTimeoutAction=reboot-force` on `basic.target`. If the early boot (`sysinit.target` with the local filesystems and `fsck`, sockets, paths, timers) has not finished 15 minutes after it started, systemd reboots without stopping the units first. A normal boot reaches `basic.target` within about 10 s. `repartition` runs in the initramfs, before systemd, and doesn't count.

The deadline is deliberately not on `multi-user.target`: on a station without a trusted clock, the observation services wait for `time-sync.target` for as long as it takes ([time.md](time.md)), and `multi-user.target` is never reached. Later services have their own start timeouts, so they fail instead of hanging.

To check the effective settings: `systemctl show basic.target -p JobTimeoutUSec -p JobTimeoutAction` and `systemctl cat emergency.service`.

## Summary of a High-Reliability Configuration

1. **`config.txt`**:
   ```
   # Enable watchdog early to protect boot process
   kernel_watchdog_timeout=10
   ```

2. **`cmdline.txt`**:
   ```
   ... panic=10 oops=panic hung_task_panic=1 sysctl.kernel.hung_task_timeout_secs=300 sysctl.kernel.panic_on_rcu_stall=1 bcm2835_wdt.nowayout=1 watchdog.open_timeout=30
   ```

3. **`system.conf`**:
   ```
   RuntimeWatchdogSec=10
   CrashReboot=yes
   ```

4. **Emergency/rescue reboot and boot deadline** (drop-ins, see above).

## Crash Logs

A panic reboots the station 10 seconds later, and its kernel log would be gone with it: the journal on the SD card misses the last messages, and those of a hung storage cannot reach it at all. tsOS keeps the kernel log of a panic or oops in RAM across the reboot and puts it into `/data` at the next boot.

1. **ramoops** (`config.txt`, set in the Pifile): `dtoverlay=ramoops` on `[pi3]`, `ramoops-pi4` on `[pi4]`, `ramoops-pi5` on `[pi5]`. Each reserves 64 KiB at 176 MiB (`0x0b000000`) for four records of 16 KiB. On a panic or oops, the kernel writes the end of its log into the next record. A watchdog reset or reboot keeps the RAM; a power loss does not.
2. **`systemd-pstore.service`** (systemd's, enabled by Debian's preset): at boot, it copies the records from `/sys/fs/pstore` to `/var/lib/systemd/pstore/` (`dmesg-ramoops-0`, ...), logs each one to the journal with its content in the `FILE` field, and frees it in pstore. It replaces files of the same name, so the next crash would overwrite the previous one.
3. **`tsos-pstore-data.service`** ([tsos-pstore-data](../usr/local/sbin/tsos-pstore-data)): starts when `/var/lib/systemd/pstore` is not empty and moves each record to

   `/data/<host>/pstore/<host>_<YYYY-MM-DD>_<HHMMSS>_<record>.txt`

   The time is when the station moved the record, at the first boot after the crash; the crash happened before that boot. As everywhere under `/data` ([time.md](time.md)), it is only written once the clock is trusted: the script waits for `time-sync.target` (inside the process, so that `multi-user.target` is not held). If `/data` is not mounted (no datafs), the unit fails and the records stay for the next boot.

Operators download the files over HTTP (`/data/`, login required) or SFTP. They contain the kernel log, including kernel addresses.

Inside a record, `Panic#1 Part1` or `Oops#1 Part1` in the first line names the cause, and the log's timestamps are seconds since that boot.

### Checking a station

```sh
ls /sys/fs/pstore                      # records not yet saved (empty after boot)
journalctl -u systemd-pstore -b        # "PStore dmesg-ramoops-0 moved to ..."
journalctl -u tsos-pstore-data -b      # "Moved ... to /data/<host>/pstore/..."
```

To test it on a station that may reboot, panic the kernel as `root` (`pi` has no sudo, [security.md](security.md)): `echo c > /proc/sysrq-trigger`.

## References

- [Raspberry Pi Documentation - kernel_watchdog_timeout](https://www.raspberrypi.com/documentation/computers/config_txt.html#kernel_watchdog_timeout)
- [Raspberry Pi Forums - Watchdog Timer 15 Second Limit](https://forums.raspberrypi.com/viewtopic.php?t=9526)
