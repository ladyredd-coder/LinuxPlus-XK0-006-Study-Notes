# Domain 2.1: systemd, Service Management & Logging (CompTIA Linux+ XK0-006)

## 1. systemd Architecture & Unit Types

`systemd` is the first userspace process (**PID 1**) started by the Linux kernel. It initializes hardware, mounts filesystems, and manages services in parallel using **unit files**.

| Unit Extension | Purpose / What It Controls |
| :--- | :--- |
| `.service` | Background daemons and system services (`sshd.service`, `nginx.service`). |
| `.target` | Logical groups of units used to define system states (replaces legacy SysV runlevels). |
| `.timer` | Scheduled tasks managed by `systemd` (modern replacement for `cron`). |
| `.socket` | Network or IPC sockets that activate a service on demand when traffic arrives. |
| `.mount` | Filesystem mount points controlled by `systemd`. |

---

## 2. Unit File Locations & Priority Order

When `systemd` loads a unit file, it checks three directories in strict order from highest to lowest priority:

1. **`/etc/systemd/system/`** — **Highest priority.** Local administrator custom unit files and drop-in overrides (`*.service.d/override.conf`).

2. **`/run/systemd/system/`** — Runtime temporary unit files generated dynamically while booted (cleared on reboot).

3. **`/usr/lib/systemd/system/`** (or `/lib/systemd/system/`) — **Lowest priority.** Default unit files installed by vendor packages (never edit directly; updates will overwrite them).

---

## 3. Must-Know `systemctl` Service Commands

| Command | Purpose / What It Does |
| :--- | :--- |
| `systemctl status <unit>` | Shows whether a service is active/running, enabled at boot, its PID, and recent log lines. |
| `systemctl start <unit>` | Starts a service **immediately** (does not persist across reboots). |
| `systemctl stop <unit>` | Stops a running service immediately. |
| `systemctl restart <unit>` | Stops and starts a service (interrupts active connections). |
| `systemctl reload <unit>` | Reloads configuration files without dropping active connections (if supported). |
| `systemctl enable <unit>` | Creates a symlink so the service starts **automatically at boot** (does not start it now). |
| `systemctl enable --now <unit>` | Enables the service for boot **and** starts it immediately in one step. |
| `systemctl disable --now <unit>` | Stops the service immediately **and** prevents it from starting at boot. |
| `systemctl mask <unit>` | Links the unit to `/dev/null` so it **cannot** be started manually or by another service (`unmask` reverses it). |
| `systemctl edit <unit>` | Opens a safe drop-in override file (`/etc/systemd/system/<unit>.d/override.conf`). |
| `systemctl daemon-reload` | Reloads `systemd` manager configuration after manually creating or editing unit files. |
| `systemctl --failed` | Lists all units that failed to start or crashed. |

---

## 4. `systemd` Targets vs. Legacy Runlevels

| `systemd` Target | Legacy Runlevel | System State / Purpose |
| :--- | :--- | :--- |
| `poweroff.target` | Runlevel 0 | Shuts down and powers off the system. |
| `rescue.target` | Runlevel 1 | Single-user root shell with basic local filesystems mounted (for recovery). |
| `multi-user.target` | Runlevels 2, 3, 4 | Full multi-user command-line mode with networking enabled (**standard server mode**). |
| `graphical.target` | Runlevel 5 | Multi-user mode plus graphical desktop environment (GUI). |
| `reboot.target` | Runlevel 6 | Reboots the system. |
| `emergency.target` | Emergency | Minimal root shell with `/` mounted read-only and almost no services started. |

- **Switch target immediately (temporary):** `systemctl isolate multi-user.target`

- **Set permanent default boot target:** `systemctl set-default multi-user.target`

---

## 5. System Logging (`journald` & `rsyslog`)

- **`systemd-journald`:** Collects structured binary logs from the kernel, boot process, and all `systemd` services. Queried using `journalctl`.

  - `journalctl -u sshd.service` — Shows logs for a specific service.

  - `journalctl -f` — Follows live log output in real time (like `tail -f`).

  - `journalctl -p err` — Filters logs by priority level (`emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`).

  - `journalctl --since "1 hour ago"` or `--since "2026-12-30 10:00:00"` — Filters logs by time window.

  - `journalctl -b -1` — Displays logs from the **previous boot** (crucial after a crash).

- **Making `journald` Logs Persistent Across Reboots:** By default on many distros, logs live in volatile `/run/log/journal/`. Create `/var/log/journal` (`mkdir -p /var/log/journal && systemctl restart systemd-journald`) or set `Storage=persistent` in `/etc/systemd/journald.conf`.

- **Traditional Text Logs (`/var/log/`):** Managed by `rsyslog` (`/etc/rsyslog.conf`):

  - `/var/log/messages` (RHEL) or `/var/log/syslog` (Debian/Ubuntu) — General system logs.

  - `/var/log/secure` (RHEL) or `/var/log/auth.log` (Debian/Ubuntu) — SSH logins, `sudo` usage, and authentication events.

---

## 6. Exam Tips & Troubleshooting Gotchas

- **Service Won't Start (`Unit is masked`):** If `systemctl start <service>` fails with `Unit is masked`, another admin or package linked it to `/dev/null`. Run `systemctl unmask <service>` first, then `systemctl enable --now <service>`.

- **Edited Unit File Ignored:** Whenever you manually edit a `.service` or `.timer` file inside `/etc/systemd/system/`, you **must** run `systemctl daemon-reload` before restarting the service, or `systemd` will keep using the cached version in memory.

- **Checking Why a Service Crashed Before Reboot:** Use `journalctl -u <service> -b -1` to inspect logs from the prior boot session.
