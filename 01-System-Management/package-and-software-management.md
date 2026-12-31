# Domain 1.4: Package & Software Management (CompTIA Linux+ XK0-006)

## 1. Package Management Architecture

Linux distributions manage software at two levels:

1. **Low-Level Package Tools (`dpkg`, `rpm`):** Install, query, and remove individual local package files (`.deb` or `.rpm`). They **do not** automatically download dependencies from remote repositories.

2. **High-Level Package Managers (`apt`, `dnf` / `yum`, `zypper`):** Connect to remote repositories, resolve dependency trees automatically, download packages, and call `dpkg` or `rpm` underneath to install them.

---

## 2. Side-by-Side Command Reference (Debian/Ubuntu vs. RHEL/Rocky)

| Task | Debian / Ubuntu (`apt` & `dpkg`) | RHEL / Rocky / Fedora (`dnf` & `rpm`) |
| :--- | :--- | :--- |
| **Refresh repository metadata** | `apt update` | `dnf check-update` (or `dnf makecache`) |
| **Install a package** | `apt install <pkg>` | `dnf install <pkg>` |
| **Upgrade all installed packages** | `apt upgrade` (or `apt full-upgrade`) | `dnf upgrade` |
| **Remove a package (keep configs)** | `apt remove <pkg>` | `dnf remove <pkg>` |
| **Remove package + config files** | `apt purge <pkg>` | `dnf remove <pkg>` removes the package; modified RPM configuration files may be kept as `.rpmsave` files. |
| **Clean unused dependencies** | `apt autoremove` | `dnf autoremove` |
| **Search repositories by keyword** | `apt search <keyword>` | `dnf search <keyword>` |
| **Find which package owns a file** | `dpkg -S /path/to/file` | `rpm -qf /path/to/file` (or `dnf provides <file>`) |
| **List all files inside a package** | `dpkg -L <pkg>` | `rpm -ql <pkg>` |
| **List all installed packages** | `dpkg -l` (or `apt list --installed`) | `rpm -qa` (or `dnf list installed`) |
| **Install a local downloaded file** | `apt install ./file.deb` (or `dpkg -i file.deb`) | `dnf install ./file.rpm` (or `rpm -ivh file.rpm`) |

---

## 3. Repository Configuration Files & Signing Keys

- **Debian / Ubuntu:**

  - `/etc/apt/sources.list` and `/etc/apt/sources.list.d/*.list` (or `.sources`) — Repository URLs.

  - `/etc/apt/trusted.gpg.d/` or `/usr/share/keyrings/` — GPG public keys verifying package authenticity.

- **RHEL / Rocky / Fedora:**

  - `/etc/yum.repos.d/*.repo` — Repository definitions (`baseurl`, `enabled=1`, `gpgcheck=1`).

  - `/etc/pki/rpm-gpg/` — GPG public keys (`rpm --import <key>` imports a new key).

---

## 4. Universal Packages, Libraries & Compiling from Source

- **Sandboxed / Universal Packages:**

  - **Snap (`snapd`):** Canonical's self-contained packages (`snap install`, `snap list`, `snap refresh`).

  - **Flatpak:** Desktop-focused sandboxed apps (`flatpak install`, `flatpak list`, `flatpak update`).

  - **AppImage:** Single executable file run directly (`chmod +x app.AppImage && ./app.AppImage`) with no installation required.

- **Shared Libraries (`ldd` & `ldconfig`):**

  - `ldd /usr/bin/ssh` — Lists all shared `.so` (Shared Object) libraries required by an executable.

  - `/etc/ld.so.conf` & `/etc/ld.so.conf.d/*.conf` — Paths searched for shared libraries.

  - `ldconfig` — Rebuilds the `/etc/ld.so.cache` shared library cache after adding new library directories.

- **Compiling Software from Source Code (Tarball Workflow):**

  1. Extract archive: `tar -xzvf app-1.0.tar.gz && cd app-1.0`

  2. Check dependencies & generate Makefile: `./configure`

  3. Compile source code into binaries: `make`

  4. Copy compiled binaries into system paths: `sudo make install`

---

## 5. Exam Tips & Troubleshooting Gotchas

- **Broken Dependencies After `dpkg -i`:** If installing a local `.deb` file with `dpkg -i` fails due to missing dependencies, immediately run `apt --fix-broken install` (or `apt install -f`) to pull down the missing packages.

- **Preventing Accidental Kernel/App Upgrades:**

  - **Ubuntu/Debian:** `apt-mark hold <pkg>` locks a package version (`apt-mark unhold <pkg>` unlocks it).

  - **RHEL/Rocky:** Add `exclude=kernel*` in `/etc/dnf/dnf.conf` or use the `versionlock` plugin (`dnf versionlock add <pkg>`).

- **Missing Command Lookup:** If a troubleshooting scenario says a command like `dig` or ` semanage` is missing and you don't know the package name, run `dnf provides */semanage` (RHEL) or `apt-file search semanage` (Debian/Ubuntu).
