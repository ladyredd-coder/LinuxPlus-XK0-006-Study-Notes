# Domain 1.3: Kernel Modules & Hardware Management (CompTIA Linux+ XK0-006)

## 1. Linux Kernel & Loadable Kernel Modules (LKMs)

- **What is a Kernel Module?** A piece of code (usually a hardware driver or filesystem driver) that can be dynamically loaded into or unloaded from the running Linux kernel without rebooting.

- **Module File Extension:** `.ko` (Kernel Object), or compressed `.ko.xz` / `.ko.zst`.

- **Where Modules Live:** `/lib/modules/$(uname -r)/kernel/`

- **`modprobe` vs. `insmod`:**

  - `modprobe` is the **preferred** command because it automatically resolves and loads any required dependency modules first.

  - `insmod` inserts a single `.ko` file directly by full path without checking dependencies (rarely used manually).

---

## 2. Dynamic Device Management (`udev` & `sysfs`)

- **`sysfs` (`/sys`):** Virtual filesystem in RAM exposing kernel objects, hardware buses, and driver attributes.

- **`udev` (`systemd-udevd`):** Userspace device manager that listens for kernel `uevents` when hardware is plugged in or removed, dynamically creates device nodes in `/dev/`, and applies custom permissions/naming rules.

- **Rule Directories:**

  - `/usr/lib/udev/rules.d/` — Default vendor/system `udev` rules (do not edit).

  - `/etc/udev/rules.d/` — Custom administrator `udev` rules (higher priority; override system rules).

- **Reloading `udev` Rules:** Run `udevadm control --reload-rules && udevadm trigger` after adding or editing a rule.

---

## 3. Essential Configuration Files & Directories

| File / Directory Path | Purpose & What It Controls |
| :--- | :--- |
| `/lib/modules/$(uname -r)/` | Stores all compiled kernel modules and `modules.dep` dependency map for the active kernel. |
| `/etc/modules-load.d/*.conf` | Lists kernel modules that `systemd` should **automatically load at boot**. |
| `/etc/modprobe.d/*.conf` | Sets custom module parameters (`options`) or prevents modules from loading (`blacklist`). |
| `/etc/sysctl.conf` & `/etc/sysctl.d/*.conf` | Sets persistent **kernel runtime parameters** (e.g., enabling IP forwarding or tuning swap). |
| `/proc/sys/` | Virtual directory where live `sysctl` kernel parameters can be read or toggled in real time. |
| `/proc/cpuinfo` & `/proc/meminfo` | Live hardware details for CPU cores/flags and RAM/swap usage. |

---

## 4. Must-Know Hardware & Kernel Commands

| Command | Purpose / What It Does |
| :--- | :--- |
| `lsmod` | Lists all currently loaded kernel modules, their memory size, and usage count. |
| `modinfo <module>` | Displays details about a module: file path, description, author, dependencies, and parameters. |
| `modprobe <module>` | Loads a kernel module along with all of its required dependencies. |
| `modprobe -r <module>` | Safely unloads a kernel module and any unused dependencies (replaces older `rmmod`). |
| `depmod -a` | Rebuilds the `modules.dep` dependency database after manually adding new modules. |
| `sysctl -a` | Displays all active kernel runtime parameters. |
| `sysctl -p` | Loads `/etc/sysctl.conf` by default; use `sysctl --system` to load the system configuration files, including `/etc/sysctl.d/`. |
| `lspci` (`-k` or `-v`) | Lists all **PCI/PCIe devices** (GPUs, NICs, NVMe controllers); `-k` shows the active kernel driver. |
| `lsusb` (`-v` or `-t`) | Lists all connected **USB buses and devices**. |
| `lscpu` | Displays structured CPU architecture info (cores, threads, sockets, virtualization support). |
| `lshw` (`-short`) | Comprehensive inventory of all system hardware (memory, motherboard, storage, network). |
| `dmidecode` | Reads BIOS/UEFI **SMBIOS/DMI** tables (serial numbers, BIOS version, RAM slot capacities). |

---

## 5. Exam Tips & Troubleshooting Gotchas

- **Blacklisting a Conflicting Driver:** If a hardware driver causes a kernel panic or conflicts with a proprietary driver (like `nouveau` vs. NVIDIA), create `/etc/modprobe.d/blacklist.conf` containing `blacklist nouveau`, then regenerate `initramfs` (`dracut -f` on RHEL or `update-initramfs -u` on Ubuntu) so it doesn't load during early boot.

- **Persistent Kernel Tuning (`sysctl`):** Running `sysctl -w net.ipv4.ip_forward=1` changes the setting **immediately**, but it resets on reboot. Always save the line inside `/etc/sysctl.d/99-custom.conf` and run `sysctl --system` to make it permanent.

- **Module Won't Unload (`Module is in use`):** `modprobe -r` will fail if a device or filesystem is actively using that module. Unmount the filesystem or bring down the network interface (`ip link set eth0 down`) before unloading the driver.

- **Checking Which Driver Controls a Device:** Run `lspci -k` to see both the `Kernel driver in use` and `Kernel modules` available for every PCI device.
