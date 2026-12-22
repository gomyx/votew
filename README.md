# votew

Systemd unit validator: votew reads service and timer files and points out settings that are legal, ignored, or quietly dangerous.

## Background

systemd is forgiving. Misspell `RestartSec` and the unit still loads, with one line buried in the journal. Put `StartLimitBurst` in `[Service]` instead of `[Unit]` and, depending on the version, it does nothing. votew turns these into errors you see before deploying.

## Install

```sh
dpkg -i unzet_amd64.deb
```

or build from source with `meson setup build && ninja -C build`. It does not need a running systemd, so it works inside a container on a build machine.

## Checking files

```sh
votew deploy/*.service deploy/*.timer
```

```
worker.service:11  error  unknown key "RestartSecs" (did you mean RestartSec?)
worker.service:14  warn   ExecStart uses a relative path
worker.service:19  warn   Type=forking without PIDFile=
worker.timer       error  no matching worker.service among the inputs
```

## Hardening score

`votew harden worker.service` lists the sandboxing options that are absent, ordered by how much they usually buy against how likely they are to break something:

1. `NoNewPrivileges=yes`
2. `ProtectSystem=strict` with an explicit `ReadWritePaths=`
3. `PrivateTmp=yes`
4. `User=` or `DynamicUser=yes`
5. `RestrictAddressFamilies=`
6. `SystemCallFilter=@system-service`

Add them one at a time and restart between each. A syscall filter that is too tight shows up as a process killed by signal 31, which is confusing the first time you meet it.

## Restart loops

A service with `Restart=always` and no delay can burn through the default start limit in under a second and then stay dead. votew estimates how long a crashing process would keep being retried with your current values and prints that figure, for example `gives up after 0.6s`. Most people want minutes, which means raising `RestartSec` or widening `StartLimitIntervalSec`.

## Drop-ins

Pass the directory that holds `worker.service.d/*.conf` and the fragments are merged in lexical order before checking. Remember that list settings such as `ExecStart` accumulate across fragments until an empty assignment clears them. votew reports a second `ExecStart` in a simple service as an error and suggests the clearing line.

## Targeting a version

```sh
votew --systemd 249 *.service
```

Keys introduced after the chosen release are flagged, which saves you from developing against a newer laptop and deploying to an older server.

## Limits

Template units are checked as written; specifiers like `%i` are not expanded. Generator output, sockets passed by activation and anything decided at boot are outside what a static reading can know.

## Timers

Timer files get their own checks. `OnCalendar` expressions are expanded and the next three firing moments are shown, so `Mon *-*-1..7` can be confirmed to mean the first Monday of a month. A timer without `Persistent=true` silently skips runs missed while the machine was powered off, which matters for backups on laptops and is irrelevant for a heartbeat. votew mentions it once and leaves the decision to you.

## Exit status

The process returns 0 for a clean set of files, 1 when only warnings were printed and 2 for errors, so a deployment script can stop on the last and merely log the middle one.
