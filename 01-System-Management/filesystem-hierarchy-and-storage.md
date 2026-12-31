# Domain 1.2: Filesystem Hierarchy & Storage Management (CompTIA Linux+ XK0-006)

## 1. Filesystem Hierarchy Standard (FHS)

| Directory | Purpose & What Is Stored Inside |
| :--- | :--- |
| `/` | Root directory; the top-level starting point of the entire Linux filesystem tree. |
| `/bin` & `/usr/bin` | User command binaries (`ls`, `cp`, `cat`, `grep`); these paths are commonly merged on current distributions. |
| `/sbin` & `/usr/sbin` | System administration binaries (`fdisk`, `reboot`, `ip`); these paths are commonly merged on current distributions. |
| `/etc` | Host-specific system configuration files (no binaries). |
| `/var` | Variable data that changes frequently: logs (`/var/log`), mail, print spools, web content. |
| `/tmp` | Temporary files cleared automatically on reboot (sticky bit set: `drwxrwxrwt`). |
| `/dev` | Device files representing hardware (disks like `/dev/sda`, `/dev/nvme0n1`, terminals). |
| `/proc` | Virtual filesystem in RAM exposing running kernel and process info (`/proc/cpuinfo`, `/proc/meminfo`). |
| `/sys` | Virtual filesystem exposing hardware devices, drivers, and kernel subsystems (`sysfs`). |
| `/mnt` & `/media` | `/mnt` is for temporary manual admin mounts; `/media` is for auto-mounted removable media (USB). |
| `/opt` | Optional add-on third-party application software packages. |
| `/home` & `/root` | Personal directories for standard users (`/home/username`) and the root user (`/root`). |

---

## 2. Storage Architecture & Partitioning

- **Device Naming Conventions:**

  - **SATA / SCSI / USB drives:** `/dev/sda`, `/dev/sdb` (partitions: `/dev/sda1`, `/dev/sda2`).

  - **NVMe SSDs:** `/dev/nvme0n1`, `/dev/nvme0n2` (partitions: `/dev/nvme0n1p1`, `/dev/nvme0n1p2`).

  - **Virtual Disks (KVM/QEMU):** `/dev/vda`, `/dev/vdb`.

- **Partitioning Tools:**

  - `fdisk /dev/sdX` — Interactive partitioning for MBR and GPT disks (capabilities depend on the installed version).

  - `gdisk /dev/sdX` — Interactive partitioning for **GPT** disks.

  - `parted /dev/sdX` — Supports both MBR and GPT; ideal for scripting and resizing.

  - `partprobe` — Forces the kernel to re-read the partition table without rebooting.

---

## 3. Filesystems & Mounting (`/etc/fstab`)

- **Common Linux Filesystems:**

  - **ext4:** Default general-purpose journaling filesystem on Debian/Ubuntu; supports `resize2fs` (grow online, shrink offline).

  - **XFS:** Default high-performance journaling filesystem on RHEL/Rocky; supports `xfs_growfs` (**can only grow, cannot shrink**).

  - **Btrfs / ZFS:** Copy-on-Write (CoW) filesystems with built-in snapshots, compression, and volume pooling.

  - **vfat / exFAT:** Used for UEFI EFI System Partitions (`/boot/efi`) and cross-platform USB drives.

- **Persistent Mounting (`/etc/fstab`):**

  Every line in `/etc/fstab` has **6 fields**:

  1. **Device / UUID:** `UUID=xxxx-xxxx` (preferred over `/dev/sdb1` because device letters can shift).

  2. **Mount Point:** `/data` or `none` (for swap).

  3. **Filesystem Type:** `ext4`, `xfs`, `swap`, `nfs`, `cifs`.

  4. **Mount Options:** `defaults`, `ro` (read-only), `noexec`, `nosuid`, `_netdev` (wait for network).

  5. **Dump:** `0` (disable backup dump) or `1` (enable).

  6. **Fsck Order:** `0` (skip check), `1` (root `/` filesystem), `2` (all other local filesystems).

---

## 4. Logical Volume Manager (LVM) Stack

LVM abstracts physical disks into flexible, resizable storage pools in three layers:

1. **Physical Volumes (PVs):** Raw disks or partitions initialized for LVM (`pvcreate /dev/sdb1`).

2. **Volume Groups (VGs):** Storage pool combining one or more PVs (`vgcreate vg_data /dev/sdb1 /dev/sdc1`).

3. **Logical Volumes (LVs):** Virtual partitions carved out of a VG and formatted with a filesystem (`lvcreate -L 20G -n lv_apps vg_data`).

- **One-Step Resize Command:**

  - `lvextend -r -L +10G /dev/vg_data/lv_apps` — Extends the LV by 10 GB **and** automatically resizes the underlying filesystem (`-r`) in one command.

---

## 5. Must-Know Storage & Disk Commands

| Command | Purpose / What It Does |
| :--- | :--- |
| `lsblk` | Lists all block devices, partitions, mount points, and LVM layers in a tree view. |
| `blkid` | Displays the **UUID** and filesystem type (`TYPE`) of block devices for `/etc/fstab`. |
| `df -hT` | Shows disk space usage, available space, and filesystem types in human-readable format. |
| `du -sh /var/log/*` | Summarizes directory and file sizes to locate what is filling up a disk. |
| `mkfs.ext4 /dev/sdb1` | Formats a partition or logical volume with the `ext4` filesystem (`mkfs.xfs` for XFS). |
| `mount -a` | Mounts all entries listed in `/etc/fstab` (used to test syntax before rebooting). |
| `findmnt` | Displays all currently mounted filesystems and verifies `/etc/fstab` options. |
| `mkswap` & `swapon -a` | Formats a swap partition/file and activates all swap spaces defined in `/etc/fstab`. |
| `pvs`, `vgs`, `lvs` | Compact summary views of LVM Physical Volumes, Volume Groups, and Logical Volumes. |

---

## 6. Exam Tips & Troubleshooting Gotchas

- **Testing `/etc/fstab` Safely:** Run `mount -a` after editing `/etc/fstab` to catch many syntax and mount errors. A bad required entry can cause boot problems; options such as `nofail` change the behavior for a failed mount.

- **"No Space Left on Device" When `df -h` Shows Free Space:** Check **inodes** with `df -i`. Millions of tiny files can exhaust 100% of available inodes even when gigabytes of disk space remain.

- **Deleted File Still Holding Disk Space:** If `du` shows way less space used than `df`, a running process still has a deleted log file open. Locate it with `lsof +L1` and restart that service to release the space.

- **Unmounting Busy Directories:** If `umount /mnt` fails with `target is busy`, find which user or process is inside `/mnt` using `fuser -vm /mnt` or `lsof /mnt`.
