# Mounting Local and Network Storage

## Local filesystems

Linux makes storage available by attaching a filesystem to a directory called a mount point. Inspect devices and filesystems first:

```bash
lsblk -f
blkid
findmnt
```

Create an empty mount point, then mount the filesystem:

```bash
sudo mkdir -p /srv/data
sudo mount /dev/sdb1 /srv/data
findmnt /srv/data
```

The mount hides the mount point's prior contents until it is unmounted. Unmount by mount point (`umount /srv/data`); a busy mount often means a process has its working directory or an open file there. Find users with `fuser -vm /srv/data` or `lsof`.

## Persistent mounts with `/etc/fstab`

Use a stable UUID instead of a device letter, which can change between boots. Find UUID and type using `blkid`, then add a line with six fields:

```text
UUID=<uuid>  /srv/data  ext4  defaults  0  2
```

The fields are source, mount point, filesystem type, options, dump setting, and filesystem-check order. Use `0` for the dump field in most setups; root is usually check order `1`, other local filesystems `2`, and filesystems not checked `0`.

After editing, validate the file and mount the entries:

```bash
sudo findmnt --verify
sudo mount -a
findmnt /srv/data
```

Options such as `ro`, `noexec`, `nosuid`, `nodev`, and `nofail` change access or boot behavior. Choose them for the actual use case. A required mount with an invalid entry can cause boot trouble.

## Swap

Swap can be a partition or file. `swapon --show` displays active swap; `free -h` summarizes memory and swap. Configure persistent swap according to distribution guidance and confirm it is active after setup.

## NFS network storage

NFS provides remote Unix-like filesystem exports. The client needs an NFS client package and network access to the server. Typical discovery and temporary mount commands are:

```bash
showmount -e server.example.edu
sudo mkdir -p /mnt/course-share
sudo mount -t nfs server.example.edu:/export/course /mnt/course-share
```

A persistent NFS entry can use `_netdev` and appropriate retry/availability options, for example:

```text
server.example.edu:/export/course  /mnt/course-share  nfs  defaults,_netdev  0  0
```

Exports, firewall rules, version, and security options must agree with the server. NFS access is affected by server-side permissions and numeric user IDs.

## SMB/CIFS network storage

SMB/CIFS is commonly used to access Windows-compatible shares. A mount often uses a credentials file with restrictive permissions instead of exposing a password in shell history or `/etc/fstab`:

```bash
sudo mount -t cifs //files.example.edu/course /mnt/course-share \
  -o credentials=/root/.smb-course,uid=1000,gid=1000
```

Protect the credentials file (typically mode `600`). Exact package names, SMB versions, and options vary. Prefer an approved secure credential method and never paste real credentials into notes or command history.

## Troubleshooting checklist

- Confirm DNS and connectivity to the server, then check firewall and export/share permissions.
- Confirm the filesystem type and required client package.
- Read `mount` errors and kernel messages; use `findmnt`, `journalctl`, and `dmesg` as appropriate.
- For local storage, compare the UUID in `fstab` with `blkid` output and check mount-point permissions.
- For a network mount, account for network readiness at boot and use distribution-supported automount behavior where suitable.