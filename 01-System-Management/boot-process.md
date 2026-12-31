# Domain 1.1: The Linux Boot Process (CompTIA Linux+ XK0-006)

## 1. Boot Sequence Overview (Step-by-Step)

1. **Firmware Initialization (BIOS / UEFI)**

   - **POST (Power-On Self-Test):** Checks hardware integrity (CPU, RAM, storage) before handing off control.

   - **BIOS (Legacy):** Starts boot code from the disk's MBR. Traditional MBR partitioning supports up to 4 primary partitions and roughly 2 TiB per disk.

   - **UEFI (Modern):** Loads an `.efi` bootloader from the **EFI System Partition (ESP)**, commonly mounted at `/boot/efi` on Linux. GPT is commonly used with UEFI and supports disks larger than 2 TiB; UEFI does not require GPT in every configuration. Secure Boot may be enabled.

2. **Bootloader (GRUB2)**

   - Loads the selected Linux kernel (`vmlinuz`) and initial RAM disk (`initramfs` / `initrd`) into memory.

   - Allows selecting alternate kernels, passing temporary kernel parameters (press `e` at the GRUB menu), or booting into recovery/single-user targets.

3. **Linux Kernel & Initial RAM Disk (`initramfs`)**

   - `initramfs` provides a temporary root filesystem in RAM containing essential storage/filesystem drivers needed to mount the real root (`/`) partition.

   - Once the real root filesystem is mounted, the kernel executes PID 1 (`systemd`).

4. **System Initialization (`systemd`)**

   - Reads the default target (such as `multi-user.target` or `graphical.target`) and starts all required background services (daemons) in parallel.

---

## 2. Essential Configuration Files & Directories

- `/boot/` — Stores the compressed kernel image (`vmlinuz-*`), initial RAM disk (`initramfs-*` or `initrd.img-*`), and GRUB files.

- `/boot/efi/` — Mount point for the UEFI EFI System Partition (ESP).

- `/etc/default/grub` — **Primary file to edit** when changing GRUB settings (timeout, default entry, kernel boot parameters like `quiet` or `rhgb`).

- `/boot/grub2/grub.cfg` (RHEL/Rocky) or `/boot/grub/grub.cfg` (Debian/Ubuntu) — Auto-generated GRUB configuration file. **Never edit this file directly.**

- `/proc/cmdline` — Virtual file displaying the exact boot parameters passed to the currently running kernel.

---

## 3. Must-Know Commands & Syntax

| Command | Purpose / What It Does |
| :--- | :--- |
| `grub2-mkconfig -o /boot/grub2/grub.cfg` | Regenerates GRUB2 config after editing `/etc/default/grub` (**RHEL/Rocky/Fedora**). |
| `update-grub` | Regenerates GRUB2 config after editing `/etc/default/grub` (**Debian/Ubuntu**). |
| `cat /proc/cmdline` | Shows the active kernel boot parameters from the current boot. |
| `uname -r` | Displays the currently running Linux kernel release version. |
| `dmesg` or `journalctl -k` | Views kernel ring buffer messages generated during hardware detection and boot. |
| `systemd-analyze` | Shows total boot time broken down by firmware, loader, kernel, and userspace. |
| `systemd-analyze blame` | Lists units by recorded activation time; parallel startup means these times do not add up to total boot time. |
| `systemctl get-default` | Displays the default `systemd` boot target (`multi-user.target` or `graphical.target`). |
| `systemctl set-default multi-user.target` | Changes the default boot target to command-line mode (no GUI). |

---

## 4. Network Booting (PXE)

- **PXE (Preboot Execution Environment):** Allows a system with no local OS installed to boot over the network.

- **How it works:** The NIC sends a **DHCP** request -> receives an IP address plus the location of a **TFTP** server -> downloads the network bootloader (`pxelinux.0` or `grubx64.efi`), kernel, and `initramfs` over TFTP to begin installation or live boot.

---

## 5. Exam Tips & Troubleshooting Gotchas

- **Editing GRUB Safely:** If a question asks how to make a kernel parameter persistent across reboots, always edit `GRUB_CMDLINE_LINUX` inside `/etc/default/grub` first, then run `update-grub` (Debian/Ubuntu) or `grub2-mkconfig -o /boot/grub2/grub.cfg` (RHEL/Rocky).

- **Broken Kernel Update:** If a server fails to boot after a kernel upgrade, reboot and select the **previous working kernel** from the GRUB2 menu.

- **Password Reset / Emergency Boot:** At the GRUB2 screen, press `e`, append `rd.break` (RHEL) or `init=/bin/bash` (Debian/Ubuntu) to the `linux` line, and press `Ctrl + X` to boot into a root emergency shell.

- **BIOS vs. UEFI Partitioning:** Modern `fdisk` supports GPT as well as MBR. `gdisk` and `parted` also support GPT; UEFI firmware typically boots from an EFI System Partition.
