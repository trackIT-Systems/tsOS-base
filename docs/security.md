# Security Design: User Separation

The root/pi privilege model of tsOS-base, as of the next release. It describes the current state;
the change history is in [CHANGELOG.md](../CHANGELOG.md). "Known weaknesses" lists what is
knowingly left open, "Open items" the remaining follow-up work.

## Model

Two accounts, two trust levels:

- **`root`** — trackIT Systems (the manufacturer) and educated admins: full access for
  diagnostics, recovery and manual intervention.
- **`pi`** — the operator account. It can change application configuration, start/stop/restart
  application services, reboot, manage the network and trigger software updates. It cannot modify
  the code that runs on the device and has no sudo.

The boundary is **OS-level permissions** (file ownership/mode, polkit rules, group membership),
not sudo and not application checks. `tsconfig.service` runs as `pi`, so `tsconfig` (web, API,
web shell) is a convenience layer with exactly `pi`'s rights: a bug or injection in it is
capped at what `pi` could do anyway. The BLE gateway runs as its own user `tsconfig-ble`, which can
additionally read `/etc/shadow` (see "BLE") and otherwise acts through tsconfig's API. The one way from `pi` to `root` is `su`, and only if the image
was built with a root password (see "Root password (build-time, optional)").

`pi` cannot read root-only files, with three deliberate exceptions: the boot partition, the **full
systemd journal**, and **every NetworkManager connection including its secrets** (Wi-Fi PSKs, the
hotspot password, GSM PIN/password).

**Non-goals:** protection against root or physical access (a manufacturer admin is trusted by
definition, and there is no secure boot); isolation between operators (there is one operator
account); protecting `/data` (collected field data is deliberately world-readable/writable — this
design protects the *system*, not the *dataset*).

## Filesystem & code boundary

- **Application source trees** (`/usr/local/src/*`) are `root:root`, not group/world-writable:
  `pi` can read them while debugging, not change them. `pip install -e` runs as root at build
  time, so it does not need `pi` ownership. System-wide `git safe.directory` entries let `pi` run
  read-only git commands there ([tsOS-base.Pifile](../tsOS-base.Pifile)).
- **Binaries and unit files** (`/usr/local/bin`, `/usr/local/sbin`, `/etc/systemd/system`) are
  root-owned — a `pi` who could edit a unit file could turn "restart this service" into "run code
  as root".
- **`/home/pi`** is `pi:pi`; **`/data`** stays world-accessible (see Non-goals).

### Boot partition (`/boot/firmware`)

Mounted `uid=0,gid=0,dmask=0022,fmask=0133` ([etc/fstab](../etc/fstab)): readable by everyone,
writable by root only. Root consumes much of it, so `pi` write access would be root access:
`cmdline.txt`/`config.txt`/kernel/initramfs (`init=/bin/sh` plus a reboot is a root shell),
`wireguard.conf` (`wg-quick` runs `PostUp` and friends as root), `tsupdate.yml` (selects the
update source), and `schedule.yml` and `envsense.yml` (read by root services).

It stays readable on purpose: sshd reads `authorized_keys` as `pi` when `pi` logs in, and `pi`
reading the WireGuard key is acceptable. Consequently **nothing on the boot partition is
secret from `pi`**; root-only secrets don't belong there.

### Configuration changes

`pi` changes configuration (network, schedule, MQTT, sensors, authorized keys, `userconf.txt`,
...) through `tsconfig`'s `write-config` privileged op
([app/privileged/ops.py](../usr/local/src/tsconfig/app/privileged/ops.py)), which re-runs the
target config class's own `validate()` as root instead of trusting the unprivileged caller.
`WireguardConfig.validate()` rejects `PreUp`/`PostUp`/`PreDown`/`PostDown`/`SaveConfig`
([wireguard.py](../usr/local/src/tsconfig/app/configs/wireguard.py)).

### Config bundle on the boot partition

A `*_config.zip` placed on the boot partition is applied at the next boot by
[tsos-boot-config](../usr/local/sbin/tsos-boot-config), as root, through `tsconfig zip --force`
([architecture.md](architecture.md#config-bundle-on-the-boot-partition)). A bundle is full control
of the station: it can set `authorized_keys`, `userconf.txt` (`pi`'s password),
`hotspot.nmconnection`, `wireguard.conf`, `tsupdate.yml` and `cmdline.txt`.

- **No new way in.** Writing to the boot partition already needs root on the station or the SD
  card in hand, and either is already full control: the same files can be edited there directly,
  and `cmdline.txt` (`init=/bin/sh`) is a root shell ("Physical access is root" under Known
  weaknesses). The bundle only makes the usual way convenient.
- **Checked as a whole.** The bundle goes through the same checks as an upload in tsconfig: only
  known file names, every file parsed and validated by its config class (e.g. no
  `PostUp`/`PreUp` in `wireguard.conf`, only `pi:<sha512-crypt>` in `userconf.txt`), no config for
  a service the device lacks. If one file fails, nothing is written.
- **Applied once.** The zip is removed after the attempt, whether it was applied or not, so a
  bundle left on a card is not re-applied at every boot, e.g. over changes made later in
  tsconfig, and a rejected bundle cannot cause a reboot loop.
- **Visible.** What was applied or why it was rejected is written to `tsconfig-boot.txt` on the
  boot partition and to the journal; a rejected bundle leaves `tsos-boot-config.service` failed.
- `--force` lets a placed bundle replace files that are newer on the station: whoever placed it
  meant it.

## Service control

There is no sudoers file. Each privileged capability uses the gate native to what it controls,
and the gate is the same whether the caller is `tsconfig.service` or an interactive `pi` shell:

| Capability | Gate | File |
|---|---|---|
| Unit start/stop/restart/reload/kill/... | polkit `org.freedesktop.systemd1.manage-units`, `subject.user == "pi"`, fixed unit allowlist | [20-tsos-systemctl.rules](../etc/polkit-1/rules.d/20-tsos-systemctl.rules) |
| Reboot | polkit `org.freedesktop.login1.reboot` | [21-tsos-reboot.rules](../etc/polkit-1/rules.d/21-tsos-reboot.rules) |
| Logs (full journal) | membership in `systemd-journal` (journald gates reads by file permission) | [tsOS-base.Pifile](../tsOS-base.Pifile) |
| Network management | polkit: every `org.freedesktop.NetworkManager.*` action for group `netdev` | [10-tsos-netdev.rules](../etc/polkit-1/rules.d/10-tsos-netdev.rules) |
| Modem location sources (GNSS on/off, serving cell) | polkit `org.freedesktop.ModemManager1.Location` and `.Device.Control`, `subject.user == "pi"` | [40-tsos-modemmanager-location.rules](../etc/polkit-1/rules.d/40-tsos-modemmanager-location.rules) |
| Flashing USB disks, rpiboot (tsflash) | membership in `tsflash` (udev sets the device group) | [70-tsflash.rules](../etc/udev/rules.d/70-tsflash.rules) |
| Config write/delete/stat, overlay wipe, GSM field removal | `pkexec` + custom polkit action for one executable | [30-tsos-privileged.rules](../etc/polkit-1/rules.d/30-tsos-privileged.rules), [tsconfig-privileged](../usr/local/sbin/tsconfig-privileged) |

### Units

`manage-unit-files` (`enable`/`disable`/`mask`/`link`/...) is a separate polkit action
that is never granted, so persistent changes stay denied. The allowlist lives in the polkit rule,
not in anything operator-editable. 20-tsos-systemctl.rules lists only tsOS-base's units; each variant
adds its own (e.g. `radiotracking.service`) with the same rule in a drop-in in its repository,
`etc/polkit-1/rules.d/25-tsos-<variant>-systemctl.rules`. The check against `tsconfig.yml`'s services list in the check against `tsconfig.yml`'s services list in
`app/routers/systemd.py`, and the API's narrower verb set (`ALLOWED_SYSTEMCTL_VERBS` =
start/stop/restart/reload, [app/utils/privileged.py](../usr/local/src/tsconfig/app/utils/privileged.py)),
are UI conveniences, not the boundary. The same goes for the configured-services check on log
streaming.

`NetworkManager.service` is on the allowlist so the operator can restart it from the network page.
This also lets `pi` stop it, which cuts off a station that is only reachable over the network;
the operator already has full NetworkManager control through `netdev` (see above), so the unit
control grants no new capability.

### Reboot

`schedule_reboot()` pre-checks authorization with `pkcheck` so an HTTP caller learns
about a denial before a success response, then runs `systemctl reboot` from an in-process
`asyncio` task after the requested delay.

### Network management

`tsconfig` calls `nmcli` directly. The polkit grant is all-or-nothing:
`pi` can create, modify, activate and read the secrets of *any* connection, not only the three
`tsconfig` manages. One exception is root-mediated: clearing a cellular connection's GSM
password/PIN means editing netplan's YAML in root-owned `/etc/netplan` (`unset-gsm-fields`).

### Flashing (tsflash)

tsflash runs as `pi`, not as root. It takes any image path and any target device, so running it
as root (sudo or `pkexec`) would let `pi` flash its own SD card or copy root-only files onto a
stick. Instead, [70-tsflash.rules](../etc/udev/rules.d/70-tsflash.rules) gives group `tsflash`
read/write on USB-attached whole disks and on Raspberry Pis in USB boot mode (rpiboot). The SD
card and its partitions stay `root:disk`, and a USB disk named by the kernel's `root=` (a
station booted from USB) is left out as well. Anyone with a `pi` shell can overwrite any other USB
disk attached to the station.

tsflash cannot unmount as `pi`: a stick that is mounted (by devmon, which tsflash refuses to run
next to, or by hand as root) fails to flash.

### `tsconfig-privileged` via `pkexec`

Operations with no D-Bus service to attach to go through a
root-owned wrapper that execs `tsconfig`'s `app.privileged` module in Python isolated mode (`-I`)
with a reset environment, so nothing from `pi`'s environment reaches it except argv/stdin.
[systems.trackit.tsos.tsconfig-privileged.policy](../usr/share/polkit-1/actions/systems.trackit.tsos.tsconfig-privileged.policy)
pins the action to that executable path (`org.freedesktop.policykit.exec.path`); the rule grants
`pi` passwordless use. Whether `pi` may call the wrapper is polkit's decision; argument validation
is `app.privileged.ops`'s. Notes:

- *Not setuid:* the wrapper is a shell script, and Linux ignores the setuid bit on scripts.
- *Headless works:* `pkexec` checks a `unix-process` subject before any session/agent lookup,
  and with an unconditional `YES` no authentication challenge (which would need a session) occurs.
- *Build time and boot:* the Pifile's `tsconfig zip` step runs as root in a chroot with no `polkitd`,
  so `run_privileged_op()` calls the op in-process when `euid == 0`. `tsos-boot-config` uses the
  same path at boot (see "Config bundle on the boot partition"). `tsconfig.service` never runs as
  root, so only these two use it.
- `polkitd` and `pkexec` are installed explicitly; they are not in the base image.

## Accounts & credentials

### `pi`

- **Password:** from `userconf.txt` on the boot partition, default `natur` (seeded at build time).
  `userconfig.service` applies and deletes it on **every** boot; a config bundle can ship a new one
  (`pi:<sha512-crypt>` only, no renaming — [userconf.py](../usr/local/src/tsconfig/app/configs/userconf.py)).
  `usr/lib/userconf-pi/userconf-service` is replaced by a short script that runs `chpasswd -e` itself.
  Upstream's helper `/usr/lib/userconf-pi/userconf` is not called: it ends in `cancel-rename`, which
  disables `userconfig.service` (so later files would be ignored), and it resets the shell to bash
  (`RPi-Distro/userconf-pi` commit `e58fd5ca`). Without a file the service does nothing; there is no
  interactive dialog.
- **Groups:** removed from `sudo` and `adm`; member of `netdev`, `systemd-journal` and `tsflash`.
- **SSH keys:** `pi` accepts its own `~/.ssh/authorized_keys` (operator keys, also edited in
  tsconfig) and `/boot/firmware/authorized_keys` (config bundles, the SD card), which sshd reads
  in place - `Match User pi` in
  [20-tsos-authorized-keys.conf](../etc/ssh/sshd_config.d/20-tsos-authorized-keys.conf). There is
  no copy to keep in sync: a key removed from the boot partition stops working at the next login.
  `StrictModes` accepts the file because the fstab masks make it `root:root 0644` in root-owned
  `0755` directories. Every other account, `root` included, only uses its own
  `~/.ssh/authorized_keys`; Debian's default `.ssh/authorized_keys2` is not read for anyone.

### `root`

- **SSH keys** are manufacturer-controlled, committed in
  [root/.ssh/authorized_keys](../root/.ssh/authorized_keys) and baked in at build time,
  independent of the boot partition: an operator can add operator keys, never root keys. Key-based
  root SSH always works.

### Root password (build-time, optional)

The image build reads `TSOS_ROOT_PASSWORD` (passed through `docker-compose.yml`, never committed):

- **Unset** (default): `passwd -l root`. No `su`, no console or password login, no staff login,
  no path from `pi` to `root`. If SSH is unavailable, recovery needs physical access, which is root
  anyway.
- **Set:** root gets that password (`openssl passwd -6` with a fixed salt, so the hash is reproducible; `chpasswd -e`). It then opens:
  - `su` from **any** `pi` session — SSH, or `tsconfig`'s web shell, which anyone with `pi`'s
    password can reach over the network;
  - **password SSH** as root: [10-tsos.conf](../etc/ssh/sshd_config.d/10-tsos.conf) ships
    `PermitRootLogin prohibit-password`, and the build switches it to `yes` only in this case.
    Rate-limited only by sshd's defaults;
  - the **staff login** on the web form, WebDAV and BLE (below).

The builder owns uniqueness and rotation. One value reused across a fleet (e.g. one CI secret) is
a fleet-wide secret: whoever learns it has root on every device built with it.

## Operator authentication

Every network entry point requires one credential: `pi`'s password. Staff may use `root` and its
password instead, if one exists. The one exception is ecohub's config deployment from the
WireGuard server (see "Config deployment from ecohub"). Every web entry point is available over plain HTTP and,
optionally, over HTTPS with a device-local certificate (see "HTTPS (optional)").

### HTTPS (optional)

Caddy serves the same site on `:443` with certificates from its own local CA (`tls internal`).
Plain HTTP on `:80` stays and is never redirected ([Caddyfile](../etc/caddy/Caddyfile)).

- **Names.** The certificates cover `<hostname>`, `<hostname>.local`, `localhost` and
  `169.254.0.1` (the hotspot address). Clients that send no SNI, i.e. anything connecting by IP
  address, get the `.local` certificate. Any other name (e.g. a router's DNS suffix) fails the TLS
  handshake: use the IP or `.local` instead. Caddy gets the hostname from
  [caddy.service.d/tsos-hostname.conf](../etc/systemd/system/caddy.service.d/tsos-hostname.conf).
- **Trust.** Each device has its own CA, created on Caddy's first start and kept in Caddy's
  storage (`/var/lib/caddy/.local/share/caddy`, readable by `caddy` only, persistent on the
  overlay). An overlay wipe creates a new one. Nothing trusts it by default, so browsers warn.
  HTTPS always stops passive sniffing. It stops an active man-in-the-middle only for clients that
  verify the device, by importing its root (`pki/authorities/local/root.crt` in that storage, read
  as root) or by checking its fingerprint.
- **Lifetime.** Leaf certificates last 12 hours and renew automatically. Caddy 2.6 (Trixie) can't
  change that, so a device clock that is far off makes them look invalid to verifying clients.
- **Sessions.** tsconfig learns the scheme from `X-Forwarded-Proto`, which Caddy always sets and
  overwrites. A login over HTTPS gets the `Secure` cookie `__Host-tsconfig_session`, which the
  browser never sends over HTTP; logins over HTTP keep `tsconfig_session`
  ([app/auth/session.py](../usr/local/src/tsconfig/app/auth/session.py)). WebDAV's Basic
  credentials are encrypted over HTTPS.

### Web: tsconfig

- **Login.** Tracker-mode tsconfig checks `pi`'s password through PAM
  ([app/auth/pam_auth.py](../usr/local/src/tsconfig/app/auth/pam_auth.py),
  [etc/pam.d/tsconfig](../etc/pam.d/tsconfig): `pam_unix`, no `nullok`). `pam_unix` verifies the
  caller's own password via `unix_chkpwd` without root. Only `pi` and `root` can log in. Server
  mode (OIDC) is unchanged.
- **Session.** Signed HttpOnly cookie, 8-hour sliding expiry
  ([app/auth/session.py](../usr/local/src/tsconfig/app/auth/session.py)). The signing key lives on
  tmpfs in `/run/tsconfig/session.key` (directory 0700, file 0600, owner `pi`), never on disk: a
  restart of tsconfig keeps everyone logged in, a reboot (which is also when a new `pi` password
  takes effect) logs everyone out. Anyone who can read the key, i.e. `pi` or root, can forge a
  session, but they already have more than a session gives.
- **Guessing.** Exponential backoff per client (`X-Forwarded-For` from Caddy) and, more loosely,
  device-wide: three free attempts, then 1 s, 2 s, ... up to 30 s. No hard lockout, because that
  would let anyone lock an unattended device's operator out.
- **Gated:** every route, the API docs, and the shell websocket (checked on the handshake). Public:
  login form, static assets, `/auth/status`, `/api/server-mode`.
- **Trusted local requests.** A request whose TCP peer is loopback **and** that carries none of the
  forwarding headers Caddy always sets is exempt. Remote traffic always passes through Caddy, so it
  can never qualify. This is how `tsconfig-ble` calls the API (`127.0.0.1:8000`). `tstelemetry`
  does not use the API; it reads the same data with tsconfig's code in its own process.
  The cost: **any local process gets the whole API, including the shell websocket** — a `pi`
  shell — so a compromised sandboxed service (Mosquitto, `envsense`) is no longer contained.

### Config deployment from ecohub

ecohub deploys a config group to its stations without any credential: its Celery task reads the
station's config version (`GET /api/configs/`) and uploads the bundle (`POST /api/configs.zip`)
over WireGuard, through Caddy on `:80`. tsconfig lets exactly these two requests through without a
login when they come from an address in `deploy.hosts` of `/etc/tsconfig/tsconfig.yml`
([configs/tsconfig.yml](../usr/local/src/tsconfig/configs/tsconfig.yml), default `172.16.0.1`,
the WireGuard server; `is_trusted_deployer` in
[app/auth/session.py](../usr/local/src/tsconfig/app/auth/session.py)). Everything else, the bundle
download `GET /api/configs.zip` (which holds the secrets) included, still needs a login. Each
upload is logged at INFO (`Config deployment from 172.16.0.1`).

- **Where the address comes from.** tsconfig listens on `127.0.0.1` only
  ([tsconfig.service](../etc/systemd/system/tsconfig.service)), so a remote request always passes
  Caddy, which sets `X-Forwarded-For` to the client's address and drops any value the client sent
  (the Caddyfile has no `trusted_proxies`). tsconfig takes that header, and only as a single
  address. A local process can set it itself, but local processes are trusted anyway.
- **Why the address can be trusted.** WireGuard binds a packet's source address to the peer's key:
  on the server every peer has exactly its own `/32` in `AllowedIPs`, so no peer can send as
  `172.16.0.1`. The server forwards between peers, but without NAT on `wg0`, so a station or laptop
  reaching another station keeps its own address and needs a login.
- **What the server must keep that way.** `/32` `AllowedIPs` per peer, and no masquerading of
  traffic into `wg0`. NAT into `wg0` would make every peer look like `172.16.0.1`, and then every
  peer could reconfigure every station.
- **Changing it.** A customer VPN puts its own server's tunnel address into `deploy.hosts`; `[]`
  turns deployment without login off. A device config without a `deploy` section uses the shipped
  default.
- **The cost.** A bundle upload is full control of the station: it writes `authorized_keys`,
  `userconf.txt`, `wireguard.conf` and `cmdline.txt` and may reboot. Whoever can send from
  `172.16.0.1` has that, on every station, without a password (see "Known weaknesses").

### Staff login (`root`)

`root` + root's password works on the web form, WebDAV and BLE. It grants **nothing extra**: the
session, API, web shell and Filebrowser stay `pi`-level. Log lines record which account was used.

- **Check.** `unix_chkpwd` only verifies the caller's own account, and putting `pi` in `shadow` would
  expose every hash, so tsconfig runs the setuid `su -s /bin/sh -c true root` under a pty, writes
  the password after the `Password:` prompt, and treats exit status 0 as success. None of our code
  runs as root, and `pi` gains nothing it couldn't do by running `su` itself.
- **Throttling** is stricter and separate from `pi`'s: two free attempts, then up to 120 s per
  client, plus a root-wide bucket (five free, up to 60 s). At most two `su` checks run concurrently;
  further attempts are refused.
- **Limits.** Passwords with control characters or DEL don't work (the tty line discipline would
  interpret them). The check follows `/etc/pam.d/su`, so a stricter stack (e.g. `pam_wheel`)
  silently disables it. Each success logs `session opened for user root by pi`.
- **Without a root password** root is locked, the check fails, and the staff login doesn't exist.

### Filebrowser and WebDAV

[Filebrowser Quantum](https://github.com/gtsteffaniak/filebrowser) v2.1.0 serves `/data` at
`/data/` and WebDAV at **`/data/dav/data/`**. It doesn't check passwords: it uses
`auth.methods.proxy` and trusts `X-Forwarded-User` from Caddy
([filebrowser.yml](../etc/filebrowser/filebrowser.yml), whose comments list the configuration
traps to avoid). Caddy ([Caddyfile](../etc/caddy/Caddyfile)):

1. deletes any client-supplied `X-Forwarded-User`;
2. asks tsconfig `GET /auth/check` (`forward_auth`): the session cookie for the web UI, or — for
   `/data/dav/*` only — HTTP Basic `pi`/`root` + password, checked like the login (with the same
   backoff; `429`/`401` + `WWW-Authenticate`). A password verified in the last 60 s is cached in
   memory as a keyed digest, so a changed password stops working within a minute;
3. replaces the Basic header with a dummy, so the real password never reaches Filebrowser;
4. forwards with `X-Forwarded-User: pi`.

Filebrowser listens on loopback only and must never be reachable except through Caddy; any local
process can reach `127.0.0.1:8080` and claim to be `pi` (the same exposure as trusted local
requests). It runs as `pi` ([filebrowser.service](../etc/systemd/system/filebrowser.service)), so
uploaded files belong to the operator. A Filebrowser compromise is a `pi` compromise, limited by
`ProtectSystem=strict`, `ProtectHome`, `ReadWritePaths=/data`, `PrivateTmp` and
`NoNewPrivileges`.

There is no SMB share: Samba is removed, because SMB needs an NT hash that can't be derived from
the crypt hash in `userconf.txt`. `/data` is reached over HTTP, WebDAV or SSH/SFTP as `pi`.

### MQTT over WebSocket

tsconfig's live dashboard subscribes to the local broker from the browser, so Mosquitto serves
MQTT over WebSockets and Caddy exposes it at **`/mqtt`** ([mosquitto.conf](../etc/mosquitto/mosquitto.conf),
[Caddyfile](../etc/caddy/Caddyfile)):

- **Listeners.** `1883` on `127.0.0.1` and `::1` (local services; both, because `localhost` resolves
  to either) and `9001` on `127.0.0.1` with `protocol websockets`. All three allow anonymous
  clients, and none is reachable from the network. Mosquitto drops its implicit listener as soon
  as one is declared, which is why they are spelled out.
- **`per_listener_settings true`.** `allow_anonymous` is set per listener, so it covers only the
  loopback listeners. A listener an operator adds in `mosquitto.d` keeps Mosquitto's default
  (anonymous clients refused) unless that file allows them itself. Put the `listener` line and its
  options in the same file: options attach to the listener declared before them.
- **Caddy.** For `/mqtt`, Caddy:
  1. refuses anything with an `Origin` other than `http(s)://<the host the request was sent to>`
     (403). Browsers send `Origin` on every WebSocket handshake, so another site's page can't use
     a logged-in operator's cookie to reach the broker, whatever `SameSite` does. Clients without
     `Origin` (scripts, `mosquitto_sub` over WebSocket) pass this step;
  2. asks tsconfig `GET /auth/check` (`forward_auth`), which accepts the session cookie (HTTP Basic
     is accepted for `/data/dav/*` only) and answers a missing login with a redirect or 401. The
     `Upgrade` and `Connection` headers are dropped from that sub-request: with them, uvicorn takes
     the check for a WebSocket handshake and rejects it;
  3. proxies to `127.0.0.1:9001`.
- **What a login gets.** Read and write access to every topic: the broker has no users or ACLs.
  Accepted, because a login already gives the web shell and systemd control.
- **Known limitation.** The login is only checked when the socket opens, so a connection stays
  open after logout (or session expiry) until the client closes it.
- **Local processes** reach the broker on `1883` and `9001` directly, as before; see "Trusted local
  requests".

### BLE

`tsconfig-ble` runs as the system user `tsconfig-ble`, in the group `shadow` (for the hash login
below; BlueZ's D-Bus policy needs no group). It reaches everything else through tsconfig's API
on loopback, which is trusted by peer address, not by user. `pi` is **not** in `shadow`: neither
tsconfig nor the web shell can read hashes. The cost: whoever compromises the gateway process (the
code that parses BLE input) can read every hash, root's included, and use pi's for the hash login
or crack both offline.

- **Encrypted link.** Gated characteristics (and the login one) use BlueZ's `encrypt-*` flags, so
  BlueZ forces LE pairing. The device has no display or keypad, so pairing is Just Works
  (`NoInputNoOutput` agent): this protects against passive sniffing, **not** against an active
  man-in-the-middle during pairing.
- **Login.** Writing `{"password": "..."}` (optional `"username"`: `"pi"` default, or `"root"`) to
  the Authenticate characteristic (`00001005-...`) uses the same check as the web. It unlocks that
  connection only and ends on disconnect, after 8 hours, or on gateway restart. Failures back off
  per device and device-wide. Gated: all writes (service actions, reboot, logs, config and zip
  upload) and the systemd service list. Open: the status characteristics (system status, server
  mode, timedatectl, available services), so devices can be identified before pairing.
  `--no-auth` (alias `--no-pairing`) disables both layers.
- **Hash login (`pi` only).** Instead of the password, `{"hash": "$6$..."}` logs in as `pi` if it
  equals pi's field in `/etc/shadow` exactly (constant-time comparison; locked or empty entries
  never match). It is a convenience for the usual case where the client holds the bundle that was
  applied, whose `userconf.txt` holds that hash, and the password has not changed since. Failures
  count toward the same backoff as password failures. Consequence: **pi's hash is a BLE
  credential.** Anyone holding a bundle with `userconf.txt` (or the default image's seed) can log in
  as `pi` over BLE on every device with that hash, and the hash crosses the air in the same Just
  Works link as the password does, so a fake device or a pairing man-in-the-middle can capture it.
  Treat such bundles as secrets; to revoke, re-hash the password with a new salt (a new
  `openssl passwd -6`), which also changes the hash on every device it is applied to. `root` has no
  hash login.

### Telemetry daemon

`tstelemetry.service` publishes the device's health over MQTT and into daily CSV files (see
[telemetry.md](telemetry.md)). It replaces `mqttutil`, which evaluated Python expressions from
`/boot/firmware/mqttutil.conf` and imported whatever modules the file listed, so anyone who could
write that file (on the card, through a config bundle, or in tsconfig's Reporting tab) ran code as
`pi`. Its successor reads a fixed set of collectors from tsconfig's code; its settings,
`/etc/tsconfig/tstelemetry.yml`, are root-owned build-time data that only switch collectors on and
off and set intervals. Neither the boot partition, config bundles nor tsconfig can change them.

It runs as **`pi`**: `vcgencmd` needs `video` (`/dev/vcio_gencmd`), the WittyPi board `i2c`, and both are
`pi`'s groups. A compromised `tstelemetry` therefore has `pi`'s rights, held back by the unit's
sandbox (`ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `NoNewPrivileges`, writes only to
`/data`, only `AF_UNIX`, `AF_INET`, `AF_INET6` and `AF_NETLINK` (to list the network interfaces), no kernel tunables/modules/logs, no cgroup writes,
no namespaces, no realtime scheduling). `PrivateDevices` is off so `/dev/vcio_gencmd` and the I²C bus are
visible; `DevicePolicy=closed` allows only those two. It parses no input from the network: it
only publishes, reads local files, `/proc` and `/sys`, and asks ModemManager (`mmcli`) over D-Bus.
It also reads the kernel's clock state with `adjtimex` in read-only mode, which needs no privileges,
and chrony's tracking state with `chronyc -c tracking` over loopback UDP (the `timesync` collector),
which chrony answers without authentication and which only reads.

### Location daemon

`tslocation.service` (`tslocationd`) decides when the GNSS receiver runs and publishes measured
positions (see [location.md](location.md)). It runs as **`pi`**, like `tstelemetry`, with the same
sandbox (`ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `PrivateDevices`, `NoNewPrivileges`,
writes only to `/data`, `/run/tslocation` and `/var/lib/tslocation`, only `AF_UNIX`, `AF_INET` and
`AF_INET6`, no kernel tunables/modules/logs, no cgroup writes, no namespaces, no realtime
scheduling); `systemd-analyze security` rates it 5.3 (MEDIUM). It reads no device itself: gpsd reads the
receiver, and the daemon is gpsd's client on loopback.

To switch the modem's GNSS it needs ModemManager, which allows that only to the active local session.
[40-tsos-modemmanager-location.rules](../etc/polkit-1/rules.d/40-tsos-modemmanager-location.rules)
grants `pi` `org.freedesktop.ModemManager1.Location` (read the location) and
`org.freedesktop.ModemManager1.Device.Control` (enable location sources). The consequence: **anyone
with `pi`'s rights (SSH, the web shell, tsconfig) can also enable, disable or reset the modem, unlock
its SIM and switch its GNSS through `mmcli`**, and so interfere with the daemon's power policy. Before,
only NetworkManager (root) did that. Positions are not secret from `pi`: the reference is on the boot
partition, and gpsd answers every local user.

Its control socket, `/run/tslocation/tslocation.sock` (mode 0660, owner `pi`), has no authentication beyond the file
permissions: `pi` and `root` can read its state and ask for a fine fix (`tslocation fix`), which costs power but
changes nothing. Its settings, `/boot/firmware/tslocation.yml`, are data only (mode, intervals, distances), validated
by the daemon and by tsconfig with the same model. They reach the station like the other boot
partition files, through the privileged write path or a config bundle.

### SolarLife daemon

`solarlife.service` (`solarlifed`) holds a BLE connection to a SolarLife MPPT charge controller. It
runs as **`pi`**, like `tstelemetry`, not as a separate user like `envsense` or `tsconfig-ble`: a
dedicated user would have needed its own group for the `solarlife` CLI to be usable from the web
shell and `pi`'s SSH sessions (`pi` has no sudo). The consequence is that **a compromised
`solarlifed` has `pi`'s rights**; what holds it back is the unit's sandbox (`ProtectSystem=strict`,
`ProtectHome`, `PrivateTmp`, `PrivateDevices`, `NoNewPrivileges`, writes only to `/data`, only
`AF_UNIX`, `AF_INET` and `AF_INET6`, no kernel tunables/modules/logs, no cgroup writes, no
namespaces, no realtime scheduling). `systemd-analyze security` rates it 5.3 (MEDIUM), against 8.1
for `envsense` on the same image. The code that parses BLE input is this
daemon's, so it is as exposed as the BLE gateway, minus `shadow` access.

- **Control socket** `/run/solarlife/solarlife.sock` (directory from `RuntimeDirectory=`, socket
  mode 0660, owner `pi`): `pi` and `root` can use the `solarlife` CLI. There is no authentication
  beyond the file permissions, and the CLI can **write registers on the charge controller**
  (battery type, voltages, load switch, restore/clear). The daemon validates writes and requires
  `--force` for restore/clear/slave id/baud rate/password, but anyone who can reach the socket can
  change the charging behaviour.
- **tsconfig** (also `pi`) relays `status`, `cached` and `read` from logged-in web users to this
  socket (`POST /api/power/solarlife`, for the status page). None of them changes the controller; every
  other command, `write` among them, is refused before it reaches the socket.
- **BlueZ:** its D-Bus policy lets every user call `org.bluez`, so the daemon needs no group. It
  scans and connects as a normal D-Bus client and registers no agent and no GATT service.
- **Configuration** is `/etc/solarlife/solarlife.yml` (root-owned).

### SmartSolar daemon

`smartsolar.service` (`smartsolard`) follows a Victron SmartSolar charge controller over Bluetooth
(Instant Readout advertisements, optionally GATT) and/or a VE.Direct cable. Like `solarlifed` it runs
as **`pi`** so the `smartsolar` CLI works from the web shell and SSH without a group, with the same
consequence: **a compromised `smartsolard` has `pi`'s rights**, held back by the unit's sandbox
(`ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `NoNewPrivileges`, writes only to `/data` and
its own state directory, only `AF_UNIX`, `AF_INET` and `AF_INET6`, no kernel tunables/modules/logs,
no cgroup writes, no namespaces, no realtime scheduling). It differs from `solarlife.service` in
one point: **`PrivateDevices` is off** because the VE.Direct adapter (`/dev/ttyUSBvd0`, owned by
`dialout`, which `pi` is in) must be visible; `DevicePolicy=closed` with `DeviceAllow=char-ttyUSB rw`
and `char-ttyACM rw` limits it to USB serial devices. `systemd-analyze security` rates it 5.8 (MEDIUM).

- **Control socket** `/run/smartsolar/smartsolar.sock` (socket mode 0660, owner `pi`): `pi` and `root`
  can use the `smartsolar` CLI. There is no authentication beyond the file permissions, and the CLI can
  **write settings on the charge controller** (battery type, charge voltages, load output algorithm,
  `.vcsf` profiles) over Bluetooth and over the cable. The daemon refuses values the device would
  turn into error 119 (which only a factory reset clears) and never writes the VE.Direct port
  functions over the cable, but anyone who can reach the socket can change the charging behaviour.
- **tsconfig** relays `status`, `cached` and `read` to this socket in the same way
  (`POST /api/power/smartsolar`); other commands, including `write`, `settings` and `fetch_key`, are refused.
- **State:** the Instant Readout key, if fetched over GATT, is stored in `/var/lib/smartsolar`
  (`StateDirectory=`, mode 0700, persistent overlay). A key written into `/etc/smartsolar/smartsolar.yml`
  is readable by every local user (the file is 0644).
- **BlueZ:** reached over D-Bus as a normal client; the pairing agent (passkey `000000`) is registered
  for the duration of a pairing only.
- **VE.Direct port:** udev (`50-vedirect.rules`) names a VE.Direct cable (by its USB manufacturer/product strings, not every FTDI chip) `/dev/ttyUSBvd<n>` after its `ttyUSB<n>` (group `dialout`, 0660) and marks it `ID_MM_DEVICE_IGNORE`, so ModemManager does not probe it with AT commands. It is opened exclusively, so no other program (the former `vedirect_dump` of
  `mqttutil`, for example) can read it at the same time.
- **Configuration** is `/etc/smartsolar/smartsolar.yml` (root-owned).

### Hotspot password via the config bundle

A bundle (`tsconfig zip`, `POST /api/configs.zip`, BLE zip upload) may contain
`hotspot.nmconnection` ([app/configs/hotspot.py](../usr/local/src/tsconfig/app/configs/hotspot.py)),
which is how a server sets the hotspot password (default `BirdsAndBats`).

- The bundle's `[connection]` section and `[wifi] ssid` are discarded (the SSID follows the
  hostname). Everything else is the bundle's. The profile must parse, stay under 8 KiB and be
  `[wifi] mode=ap`.
- The file is root-only (`/etc/NetworkManager/system-connections`, 0600) and is written via
  `write-config`. tsconfig's config download endpoints skip it. This keeps the PSK out of the
  config API only; `pi` can still read it with `nmcli -s` (see "Network management").
- After writing, the profile is loaded and, if the hotspot is up, re-activated, which drops
  connected clients. An unchanged bundle touches nothing. If NetworkManager rejects the profile,
  the previous file is restored (the hotspot is the recovery path); a valid but useless profile is
  the bundle author's responsibility.
- `delete-config` refuses to delete it.
- "Only overwrite if newer" uses `stat-config` (existence and mtime via the wrapper, never content),
  and the bundle's mtime is stamped on the file after every apply.

## Software updates (`tsupdate`)

`pi` has full control of `tsupdate`, including source and channel — a deliberate exception to
"no code modification", since updates are atomic, logged and versioned. Sources are restricted to
the `trackIT-Systems` GitHub org: `ALLOWED_OWNER` and fully anchored `https`-only patterns in
[github.py](../usr/local/src/tsupdate/src/tsupdate/github.py), re-checked by
`is_allowed_source_url()` in [utils.py](../usr/local/src/tsupdate/src/tsupdate/utils.py) before
any download. Downgrades aren't supported. The download cache `/data/tsupdate` is world-writable,
so files are verified against the GitHub asset digest (size if there is none), and asset names are
reduced to a basename. A malicious release *within* the org is still trusted; signed releases would
close that gap.

## Known weaknesses

- **SSH host key MITM.** The host private keys are committed to this public repo
  (`etc/ssh/ssh_host_*`), identical on every device, with regeneration disabled. Anyone can
  impersonate a device. Whatever happens in a session is exposed, and agent forwarding (`ssh -A`)
  hands the attacker a manufacturer key. **Never use agent forwarding to devices.**
- **One public password, in clear.** The defaults are kept on purpose: the initial setup with a
  config bundle sets real values. Until it does, `pi`'s password (`natur`) and the
  hotspot PSK (`BirdsAndBats`) are published in this repo, and `pi`'s password opens tsconfig, its
  web shell, `/data`, WebDAV, BLE and SSH. There is one account for everyone, so no per-person audit
  trail. Over plain HTTP, which stays available, anyone who can sniff the hotspot, the LAN or the
  cellular path sees the login, and **WebDAV resends it with every request**. HTTPS stops that, but
  its certificate is self-signed per device: a client that doesn't verify the device's CA can
  still be man-in-the-middled. Prefer HTTPS, the hotspot's WPA2 link or WireGuard for WebDAV.
- **What `pi` reaches is broad.** Through the above: the full journal and every NetworkManager
  secret, and — if a root password is set — root via `su`.
- **The WireGuard server can reconfigure every station without a password** (see "Config
  deployment from ecohub"). Not only ecohub sends from `172.16.0.1`: every process on that host,
  every container with host networking (on the dev server Grafana, Filebrowser, the hub, the
  server-mode tsconfig, ...) and every masqueraded Docker bridge does. A compromise of any web
  service there reaches the whole fleet. Restricting connections into `wg0` on the server to
  ecohub's user (`iptables -m owner`) would narrow that.
- **Local processes are trusted** by tsconfig (including the shell) and Filebrowser; see "Trusted
  local requests". Accepted for tsOS's scope: a compromised local service ends up `pi`-level.
- **Secrets in the journal.** `pi` reads the whole journal. No service was found logging secrets
  when this was checked, but any future log line that includes one is readable by `pi` (and so by
  anyone with `pi`'s password).
- **A configured root password** is guessable over SSH, the web form, WebDAV (in clear) and BLE,
  limited only by backoff (sshd: its defaults). If reused across the fleet, it compromises every
  device at once. Use a strong per-device value, or leave it unset.
- **Mosquitto.** The broker has no authentication or TLS; it binds loopback unless an
  operator-supplied `mosquitto.d` adds a listener, which refuses anonymous clients by default.
  Through `/mqtt` a logged-in user can read and write every topic, and an open WebSocket outlives
  the login (see "MQTT over WebSocket").
- **Physical access is root** (no secure boot).

## Migration

This design applies to newly built images. Releases before the final 2026 release are not
patched: they keep their old model (shared root/`pi` keys, passwordless sudo, `pi`-owned source
trees, the world-writable `tsconfig.yml` service allowlist, the guest-writable Samba share) until
they update to the final 2026 release and from there to 2027, or are reinstalled.

There is exactly one in-place path across this boundary ([#69](https://github.com/trackIT-Systems/tsOS-base/issues/69)):
**from the final 2026 release to 2027**.

- **Update file.** `MIGRATION_BASE` in `.github/workflows/build.yml` names the final 2026
  release. Every 2027 release build then also publishes
  `tsOS-<variant>-arm64-update-<final 2026>-to-<tag>.tar.xz`: one pidiff delta, xz-compressed
  because the root filesystem differs almost completely (about 220 MB for tsOS-base, 400 MB
  for tsOS-audio). Regular deltas stay blocked by `DELTA_BASELINE`; no other 2026 release gets
  an update into 2027, because only the final one has boot slot support.
- **Trigger.** The final 2026 release's tsupdate finds that update like any other
  (`update-<its version>-to-<next>`), but takes an update into a new year series only from a
  release marked stable, never from a pre-release, whatever `include_prereleases` says. It runs
  in the maintenance window, on every station, over any link (cellular included).
- **Boot.** The 2027 kernel set goes into the inactive partition's boot slot and is tried with
  tryboot; a failed boot falls back to 2026 (see [#38](https://github.com/trackIT-Systems/tsOS-base/issues/38)).
  The slot gets 2027's kernel command line; only `systemd.hostname`, `timezone` and
  `cfg80211.ieee80211_regdom` carry over from the station.
- **Upper layer.** 2027 keeps its changes in its own directory on upperfs
  (`/media/root-rw/overlay-2027`, overlayroot `dir=`). The 2026 upper layer (`overlay/`) holds
  2026's `/etc/passwd`, `/etc/shadow` and `/etc/ld.so.cache`, which would shadow the 2027
  image; it stays untouched, so a rollback to 2026 finds it as it was.
- **Carried over.** On the first 2027 boot, `tsos-migrate-2026.service` copies only the
  network settings an operator could set on 2026 from the 2026 upper layer into 2027's
  NetworkManager keyfiles, key by key: station Wi-Fi (SSID, PSK, autoconnect), hotspot password
  and radio settings, cellular APN and credentials. The operator files on the boot partition
  (`schedule.yml`, `tsupdate.yml`, `wireguard.conf`, `mosquitto.d/`, `authorized_keys`,
  `geolocation`, the variants' configs) stay where they are. Nothing else is carried over: no
  SSH host keys, no changed `pi` password, no Filebrowser database; telemetry starts with
  tstelemetry's defaults (`mqttutil.conf` is not converted).

tsconfig's "wipe overlay" on 2027 clears everything under `/media/root-rw`, the 2026 layer
included; after such a reset, a rollback to 2026 starts with an empty upper layer.

## Open items

- **Admin keys.** `root/.ssh/authorized_keys` holds the one checked-in key for now; more admins
  will be added later. Write access to that file is the power to grant root, so it should get
  CODEOWNERS/branch protection. Revoking a key needs a rebuild and reinstall; an SSH CA with
  short-lived certificates (`TrustedUserCAKeys`) would avoid that.
- **Verifiable HTTPS.** Certificates that clients can check without importing each device's CA,
  e.g. a fleet CA distributed through the config bundle.
- **Root SSH restricted to the WireGuard interface**, so manufacturer access requires the VPN.
- **Per-device SSH host keys** (generated at first boot, removed from the repo).
