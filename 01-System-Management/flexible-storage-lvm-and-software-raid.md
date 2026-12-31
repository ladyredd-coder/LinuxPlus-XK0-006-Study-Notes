# Flexible Storage: LVM and Software RAID

## Why use LVM?

Logical Volume Manager pools capacity and separates filesystem sizing from individual disk partitions. The layers are:

1. **Physical volume (PV):** disk or partition prepared for LVM.
2. **Volume group (VG):** capacity pool made from one or more PVs.
3. **Logical volume (LV):** virtual block device allocated from a VG; it can hold a filesystem or swap.

Typical inspection and setup commands:

```bash
lsblk
pvs; vgs; lvs
pvcreate /dev/sdb1
vgcreate vg_data /dev/sdb1
lvcreate -L 20G -n lv_archive vg_data
mkfs.ext4 /dev/vg_data/lv_archive
```

These commands modify storage. Confirm device names and backups before running them; initializing a device can destroy existing data.

## Extending and reducing storage

Extend an LV and grow its filesystem together when supported:

```bash
lvextend -r -L +5G /dev/vg_data/lv_archive
```

`-r` asks LVM to resize the filesystem as well. Filesystem limits still apply: XFS can grow but cannot shrink; ext4 can shrink only while unmounted. Shrinking requires careful order and a verified backup because an undersized LV can truncate data. Check free extents first with `vgs` and `lvs`.

To add capacity, initialize another PV and extend the VG, then extend the LV:

```bash
pvcreate /dev/sdc1
vgextend vg_data /dev/sdc1
lvextend -r -L +10G /dev/vg_data/lv_archive
```

Use `pvs`, `vgs`, `lvs`, and `lsblk -f` to confirm each layer and its filesystem.

## Software RAID concepts

RAID combines multiple devices to improve availability, performance, or both. It is not a backup; it does not protect against deletion, malware, or site loss.

| Level | Minimum disks | Main property | Fault tolerance |
| --- | ---: | --- | --- |
| RAID 0 | 2 | Striping; capacity and throughput | None; one disk failure loses the array |
| RAID 1 | 2 | Mirroring | Usually one member can fail in a two-disk mirror |
| RAID 5 | 3 | Striping with distributed parity | One disk failure |
| RAID 6 | 4 | Striping with dual parity | Two disk failures |
| RAID 10 | 4 | Mirrored pairs striped together | Depends on which members fail; strong performance and redundancy |

Usable capacity is approximately the size of the smallest disk times the number of data-equivalent disks. RAID 5 loses capacity equivalent to one disk; RAID 6 loses two. RAID is commonly provided by a hardware controller or Linux `md` software RAID.

## Linux `md` RAID workflow

`mdadm` manages software RAID. Inspect before changing:

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
lsblk -f
```

A conceptual create command for three partitions in RAID 5 is:

```bash
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1
```

Creation and reassembly details vary by distribution. Monitor synchronization with `/proc/mdstat`, then create a filesystem on the array and configure array metadata and a persistent mount. Do not format member devices as if they were the assembled array.

## Operational checks

- Verify device identity, RAID level, free capacity, and current health before maintenance.
- Monitor rebuilds and replace failed members using the distribution's documented procedure.
- Keep tested backups outside the array.
- LVM and RAID solve different problems and can be layered, but that adds operational complexity.