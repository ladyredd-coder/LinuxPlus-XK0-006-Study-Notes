# Domain 2.3: Process Management & Job Scheduling (CompTIA Linux+ XK0-006)

## 1. Linux Process States & Signals

Every running program has a unique **PID (Process ID)** and a **PPID (Parent Process ID)**.

- **Common Process States (`STAT` column in `ps`):**

  - **`R` (Running / Runnable):** Actively executing on CPU or sitting in the run queue ready to run.

  - **`S` (Interruptible Sleep):** Waiting for an event or I/O (most normal idle daemons).

  - **`D` (Uninterruptible Sleep):** Waiting on I/O; signals such as `SIGKILL` may remain pending until the process leaves this state, often after the I/O completes.

  - **`T` (Stopped):** Suspended by a signal (`Ctrl + Z` or `SIGSTOP`).

  - **`Z` (Zombie / Defunct):** Process finished executing, but its parent process hasn't read its exit status yet. (Kill the **PPID** to clear a zombie, not the zombie PID itself.)

- **Essential Process Signals (`kill -l` lists the signals supported by the system; names and numbers can vary by architecture):**
| Signal Name | Number | Purpose / Effect |
| :--- | :--- | :--- |
| **`SIGHUP`** | `1` on common Linux architectures | Hangup signal; some daemons use it to reload configuration, but behavior depends on the application. |
| **`SIGINT`** | `2` | Interrupt from keyboard (**`Ctrl + C`**); asks process to stop cleanly. |
| **`SIGKILL`** | `9` | Force-kill immediately by kernel; **cannot be caught, blocked, or ignored** (last resort). |
| **`SIGTERM`** | `15` | **Default** signal sent by `kill`; requests graceful shutdown and cleanup. |
| **`SIGSTOP`** | Commonly `19` on x86/ARM Linux | Stops a process (cannot be caught or ignored; `Ctrl + Z` sends `SIGTSTP`). |
| **`SIGCONT`** | Commonly `18` on x86/ARM Linux | Resumes a stopped process. |

---

## 2. Process Monitoring, Priority & Background Jobs

| Command | Purpose / What It Does |
| :--- | :--- |
| `ps aux` | Snapshot of all running processes across all users (BSD syntax: User, PID, %CPU, %MEM, Command). |
| `ps -ef` | Full-format listing of all processes showing **PID** and **PPID** (UNIX syntax). |
| `pgrep -u jalisa sshd` | Searches for PIDs matching a process name or user (`-a` shows full command line). |
| `top` / `htop` | Interactive real-time process monitor (`k` kills PID, `r` renices, `M` sorts by memory, `P` by CPU). |
| `kill <PID>` / `kill -9 <PID>` | Sends `SIGTERM` (15) by default, or `SIGKILL` (9) to a specific PID. |
| `pkill <name>` / `killall <name>` | Sends signals to processes matched by **name** rather than PID. |
| `nice -n 10 ./backup.sh` | Starts a new command with a modified CPU priority (**niceness ranges from `-20` highest priority to `+19` lowest priority**; default is `0`). |
| `renice -n -5 -p <PID>` | Changes the niceness of an **already running** process (only `root` can set negative values). |
| `command &` | Runs a command in the **background** immediately. |
| `jobs` / `fg %1` / `bg %1` | Lists background jobs, brings job 1 to the foreground (`fg`), or resumes a stopped job in the background (`bg`). |
| `nohup ./script.sh &` | Runs a command immune to `SIGHUP` so it keeps running even after you log out (`tmux` / `screen` also preserve sessions). |

---

## 3. Scheduled Tasks: `cron`, `anacron` & `at`

- **`cron` (`crond`):** Runs recurring scheduled jobs down to the minute.

  - `crontab -e` — Edits the current user's personal crontab (`-l` lists it; `-r` removes it).

  - `/etc/crontab` and `/etc/cron.d/*` — System-wide crontabs (include an extra **username** column before the command).

  - `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/` — Drop-in script directories.

  - `/etc/cron.allow` & `/etc/cron.deny` — Controls which users can use `crontab` (if `cron.allow` exists, **only** listed users are permitted).

- **Crontab 5-Field Time Syntax:**

  ```text

  *     *     *     *     *    /path/to/command

  ┬     ┬     ┬     ┬     ┬

  │     │     │     │     └── Day of Week (0–7, where 0 and 7 = Sunday)

  │     │     │     └──────── Month (1–12)

  │     │     └────────────── Day of Month (1–31)

  │     └──────────────────── Hour (0–23)

  └────────────────────────── Minute (0–59)

  ```

  - *Examples:* `0 2 * * *` (daily at 2:00 AM), `*/15 * * * *` (every 15 minutes), `30 8 * * 1-5` (8:30 AM Monday–Friday).

- **`anacron` (`/etc/anacrontab`):** Designed for laptops/workstations that aren't powered on 24/7; checks timestamps and runs missed daily/weekly/monthly jobs shortly after boot.

- **`at` (`atd`):** Schedules a **one-time** command in the future (`echo "/opt/backup.sh" | at 03:00` or `at now + 2 hours`; `atq` lists queue, `atrm <job>` deletes).

---

## 4. `systemd` Timers (Modern `cron` Replacement)

`systemd` timers pair two files in `/etc/systemd/system/`:

1. **`backup.timer`** — Defines the schedule (`OnCalendar=daily` or `OnBootSec=5min`, `Persistent=true` catches up missed runs).

2. **`backup.service`** — Defines the actual command (`ExecStart=/usr/local/bin/backup.sh`).

- Enable the **`.timer`** unit, not the `.service` unit: `systemctl enable --now backup.timer`

- Inspect all active timers and next run times: `systemctl list-timers --all`

---

## 5. Exam Tips & Troubleshooting Gotchas

- **Zombie Process Won't Die with `kill -9`:** A process in state `Z` has exited and is waiting for its parent to collect its status. Find its `PPID` with `ps -ef`; address the parent process or wait for it to reap the child. A zombie itself cannot be killed because it has already exited.

- **Uninterruptible Sleep (`D`) & High Load Average:** Load average (`uptime` or `top`) counts processes in both `R` (running) and `D` (disk I/O wait) states. High load with low CPU usage points to a storage/NFS bottleneck.

- **Cron Script Fails When Run by `cron` but Works Manually:** `cron` runs with a minimal `PATH` (`/usr/bin:/bin`). Always use **full absolute paths** (e.g., `/usr/local/bin/script.sh` and `/usr/sbin/ip`) inside scripts and crontabs.
