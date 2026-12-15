# Logging

How tsOS services log, so the journal can be filtered by service and severity, stays quiet in normal operation, and selected messages can be forwarded over MQTT without filling a cellular link.

Every service logs to the systemd journal, stored persistently (`Storage=persistent` in [journald.conf](../etc/systemd/journald.conf)). There are no per-service log files.

## Identifiers

Each journal entry carries two names:

| Field | Set by | Used for |
| --- | --- | --- |
| `_SYSTEMD_UNIT` | systemd, always correct | `journalctl -u <unit>`, forwarding selection |
| `SYSLOG_IDENTIFIER` | the program, or systemd on its behalf | the `name[pid]:` prefix in `journalctl` output |

For stdout and stderr, systemd takes `SYSLOG_IDENTIFIER` from the executable that `ExecStart=` starts. A unit that starts its program through a wrapper therefore logs under the wrapper's name: `ExecStart=/usr/bin/env tstelemetry` logs as `env`, and `ExecStart=python3 -m uvicorn ...` logs as `python3`.

Rules:
- `ExecStart=` calls the installed program directly (`tstelemetry`, `tsscheduled`), not `python3 -c` or `python3 -m`.
- Where a wrapper cannot be avoided (`/usr/bin/env`, `python3 -m`, `sh -c`), the unit sets `SyslogIdentifier=` to the program's name.
- The identifier is the program's name, which may differ from the unit's name (`tsschedule.service` runs `tsscheduled`).

Check a unit with `journalctl -u <unit> -o verbose -n 1 | grep SYSLOG_IDENTIFIER`.

## Severity

journald stores a priority with every entry, the syslog severities of [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424#section-6.2.1). `journalctl -p warning` shows warnings and worse. Forwarding filters on this priority, so every message must carry the right one.

Python's levels map to the priorities as follows:

| Python level | Priority | Use it when |
| --- | --- | --- |
| `CRITICAL` | 2 `crit` | the service cannot continue and is about to exit |
| `ERROR` | 3 `err` | an operation failed and needs attention: a reading, a write, a request to hardware |
| `WARNING` | 4 `warning` | something unexpected happened and was handled: a retry, a fallback to defaults, a missing optional device |
| `INFO` | 6 `info` | a one-off event: start, stop, configuration loaded, connected, clock synced, update installed |
| `DEBUG` | 7 `debug` | everything repeated or detailed: polling, requests, per-reading values, protocol traces |

Priorities 0 (`emerg`), 1 (`alert`) and 5 (`notice`) are not used by tsOS services.

### Quiet in normal operation

A station that works logs nothing at the default level, `WARNING`, except a few `INFO` lines when services start.

- **Log changes of state, not states.** A failure that repeats every minute is logged once when it starts, again only when the error changes, and once when it recovers (`... works again`). The repeats go to `DEBUG`. `Daemon._failed()` and `Daemon._succeeded()` in [tstelemetry](../usr/local/src/tsconfig/app/telemetry/daemon.py) are the pattern to follow.
- **Nothing periodic above `DEBUG`.** Data that is read periodically belongs in telemetry, not in the log.
- **Shipped units do not pass `-v`.** `-v` (INFO) and `-vv` (DEBUG) are for debugging on a station, set temporarily with a drop-in (`systemctl edit <unit>`).
- **The default level is `WARNING`.** It can be changed with `LOG_LEVEL` or `-v`, as in [logging_config.py](../usr/local/src/tsconfig/app/logging_config.py).

### Python conventions

- One logger per module: `logger = logging.getLogger(__name__)`. Do not log to the root logger or through `logging.info()`.
- No `print()` for diagnostics. `print()` is for a command's output on a terminal (e.g. `tstelemetry --once`).
- Pass arguments, do not format: `logger.warning("Cannot read %s: %s", path, e)`, not an f-string. The message is then only formatted when the level is enabled.
- Tracebacks only at `ERROR`, via `logger.exception()` in an `except` block. At lower levels, log the exception's type and text. When a traceback helps with debugging, add it at `DEBUG` (`exc_info=True`).
- Messages are English, one sentence, capitalized, without a trailing period. They name what they are about (`Cannot open /dev/ttyUSB0: ...`, not `Open failed`).
- No secrets: passwords, tokens, keys and full configuration files are never logged, at any level.

## Message format

Each entry is a set of [journal fields](https://www.freedesktop.org/software/systemd/man/latest/systemd.journal-fields.html). The message text holds only what a reader needs. Everything else goes in separate fields:

| Field | Content |
| --- | --- |
| `MESSAGE` | `<logger name>: <message>`, e.g. `app.telemetry.daemon: modem failed: TimeoutError` |
| `PRIORITY` | the priority from [Severity](#severity) |
| `SYSLOG_IDENTIFIER` | see [Identifiers](#identifiers) |
| `CODE_FILE`, `CODE_LINE`, `CODE_FUNC` | where the message was logged |

- **No timestamp** in the message: journald records the time of every entry.
- **No level name** in the message: `PRIORITY` carries it, and `journalctl` colors by it.
- **The logger name stays** in the message. It names the module (`__name__`), costs a few bytes, and is what a reader looks for first.
- **The location (`CODE_*`) is never in the message.** It stays on the station, where `journalctl -o verbose` shows it, and is not forwarded. This keeps forwarded messages short without losing the location.
- **A traceback is part of `MESSAGE`,** as one entry with several lines, not one entry per line.

### How a program sets the fields

**Python services** write to the journal directly, through `JournalHandler` from [python3-systemd](https://github.com/systemd/python-systemd) (installed in the image), with `JournalHandler(SYSLOG_IDENTIFIER="<program>")` and `logging.Formatter("%(name)s: %(message)s")`. It sends all fields above over journald's [native protocol](https://systemd.io/JOURNAL_NATIVE_PROTOCOL/), plus `LOGGER`, `THREAD_NAME`, `PROCESS_NAME`, `CODE_ARGS` and, with a traceback, `EXCEPTION_TEXT`. Long messages are not cut: libsystemd sends them through a memfd. They do this when systemd has connected them to the journal: systemd then sets `JOURNAL_STREAM` (see [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#%24JOURNAL_STREAM)). Otherwise, e.g. on a terminal, in tests, or where python3-systemd is not installed (it is a C extension and does not install on macOS), they write `<LEVEL> <logger name>: <message>` to stderr. Each service has a small `log_handler()` that makes this choice: [logging_config.py](../usr/local/src/tsconfig/app/logging_config.py) for tsconfig and its daemons, `journal.py` in pysmartsolar, pysolarlife, pyenvsense, tsscheduled and tsupdate. The variants' daemons have the same `journal.py` (pyradiotracking in tsOS-vhf; soundscapepipe, aftester, bat-gm90ip and pylightbarrier in tsOS-audio; pylotekfsk in tsOS-fsk) and rely on python3-systemd from this image. Other programs use at least the stdout prefix below.

python3-systemd maps levels between the standard ones upwards (25 is `warning`, above `CRITICAL` is `alert`); tsOS services only use the standard levels. A record that cannot be sent (journald restarting) is reported on stderr by Python's `logging` error handler.

**Shell scripts and programs that only write to stdout** start each line with the priority in angle brackets, as defined in [sd-daemon(3)](https://www.freedesktop.org/software/systemd/man/latest/sd-daemon.html): `<4>Cannot reach the modem`. journald removes the prefix and sets `PRIORITY` (unit option `SyslogLevelPrefix=`, on by default). A line without a prefix is stored as `info`. A shell script can also use `systemd-cat -p warning`.

**Third-party services** (NetworkManager, ModemManager, chrony, mosquitto, the kernel) already log with priorities. They are left as they are.

## Forwarding over MQTT

`tstelemetry` publishes journal entries to the local broker, alongside its [telemetry](telemetry.md). There is no third-party log shipper. It follows the journal with `journalctl --follow --output=json` (as `pi`, which is in `systemd-journal`) and keeps the cursor of the last entry in `/var/lib/tstelemetry/journal.cursor`. A restart therefore continues where the last run stopped, including entries logged while it was down. Journal entries only go over MQTT: there are no CSV files for them, since the journal itself keeps them.

Selection happens in two places:
- **The station** publishes every unit from `info` up. `debug` is never published; it stays in the journal. The station's rate limits keep this bounded. They are set in `/etc/tsconfig/tstelemetry.yml`, which is build-time data like the rest of that file.
- **The bridge** decides which units and levels leave the station, through its topic lines. Each station's bridge is configured in `/boot/firmware/mosquitto.d`, which is the operator's to change. Changing the bridge needs no code and no image change.

### Topics

| Topic | Payload | Retained |
| --- | --- | --- |
| `<host>/tsconfig/journal/<unit>/<level>/csv` | one `;`-separated line, no header | no |
| `<host>/tsconfig/journal/<unit>/<level>/json` | object, keys in column order | no |
| `<host>/tsconfig/journal/<unit>/<level>/cbor` | array, values in column order | no |
| `<host>/tsconfig/journalstats/<format>` | counts per unit and level, see [Counts](#counts) | no |

- `<unit>` is the unit's name without `.service` (`tsschedule`, `wg-quick@wireguard`), and keeps any other suffix (`foo.timer`, `data.mount`). Kernel messages have no unit and use `kernel`. Other entries without a unit use their `SYSLOG_IDENTIFIER`. systemd's own messages about a unit, such as `tsschedule.service: Failed with result 'exit-code'`, belong to that unit, not to `init.scope`.
- `<level>` is the syslog name of the priority: `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`. These are the names `journalctl -p` takes, also used by the kernel and third-party services.
- QoS is 0, and messages are dropped while the broker is unreachable, as for telemetry.
- `time` is when the entry was logged. `synced` is true when the entry is from the current boot and the clock is synced; an entry from an earlier boot is always `false`.

The columns are `time` and `synced`, then `identifier`, `message` and `repeated`, encoded as in [Telemetry](telemetry.md#mqtt). Unlike station readings, journal entries keep their time: they are events, and can come from an earlier boot. `time` is when the entry was logged, not when it was published. The unit and level are only in the topic.

MQTT wildcards cannot express "`warning` and worse", so the bridge lists the levels it forwards:

```
# every unit, warning and worse
topic +/tsconfig/journal/+/emerg/cbor out 1
topic +/tsconfig/journal/+/alert/cbor out 1
topic +/tsconfig/journal/+/crit/cbor out 1
topic +/tsconfig/journal/+/err/cbor out 1
topic +/tsconfig/journal/+/warning/cbor out 1
# while investigating tsschedule, also its info
topic +/tsconfig/journal/tsschedule/info/cbor out 1
# counts
topic +/tsconfig/journalstats/cbor out 1
```

All units are published, not a list. An unexpected failure is most often in a unit nobody thought of, such as a full file system, the OOM killer or a failing SD card. The `services` list in `tsconfig.yml` is not used: it says what the web UI shows, and `tstelemetry` does not depend on tsconfig's settings.

### Limits

Volume is bounded by rate limits, not by compression. Payloads are not compressed, so every MQTT client can read them.

The limits apply on the station, before the bridge, and are **counted per level**. `info` entries, which the bridge mostly does not forward, therefore never use up the budget of `warning` or `err`.

| Limit | Default for every level |
| --- | --- |
| Merge repeats | the same unit, level and message within 10 minutes is sent once; when the window ends, one entry with `repeated` set to the count follows. If the message repeated, its window stays open and doubles (20, 40, 80 minutes …, up to 24 hours), so a message that never stops costs about 8 messages a day; only after a window without repeats is it new again |
| Rate per unit and level | a burst of 10 entries, then 1 per minute |
| Budget per station and level | 100 entries per hour |
| Message length | 256 characters; a message of several lines (a traceback) keeps its first and last line, joined by ` … ` |

Every limit is configurable in `tstelemetry.yml`: a default for all levels, and an override per level. The defaults are starting values, to be checked against what real stations log.

```yaml
journal:
  enabled: true
  level: info          # the lowest level published
  limits:              # for every level
    repeat_window: 600 # seconds
    repeat_window_max: 86400 # seconds, the longest a repeating message's window grows
    burst: 10
    rate: 60           # seconds per entry after the burst
    budget: 100        # entries per hour
    max_length: 256    # characters
  levels:              # what differs for single levels, for example:
    info:
      budget: 50
  ignore:              # known noise: not published, stays in the local journal
    - unit: kernel     # unit as in the topic, and/or identifier (SYSLOG_IDENTIFIER)
      message: '^Bluetooth: hci0: Opcode 0x2005 failed: -16$'  # regular expression, searched
```

An `ignore` rule matches when every field it gives matches (`unit`, `identifier`, and `message` as a regular expression). Ignored entries are not published at all, and are counted in `journalstats`, so silence stays explainable.

### Counts

`journalstats` is a collector in the usual sense: every 10 minutes it publishes one row per unit and level that had entries in that interval. It has the columns `unit`, `level`, `entries`, `dropped` (the entries the limits held back) and `ignored` (the entries an `ignore` rule matched). It costs a few bytes, shows which station has trouble and where, and shows when the limits dropped entries.
