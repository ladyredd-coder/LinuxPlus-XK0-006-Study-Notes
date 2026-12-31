# Backup and Restore

## Backup goals and planning

A backup is a separate, recoverable copy of data. RAID, snapshots, and synchronization can help with availability or recovery, but none alone replaces an independent backup. Identify what must be protected, how quickly it must return, how much data loss is acceptable, and where copies will be kept.

- **RPO (recovery point objective):** acceptable amount of lost recent data, expressed as time.
- **RTO (recovery time objective):** acceptable time to restore service.
- Keep multiple copies on separate failure domains; include an off-site or otherwise isolated copy for major incidents.
- Encrypt sensitive backups, restrict access, and protect keys separately.
- Retention should cover accidental changes and the time needed to detect an incident.
- Test restores regularly. A successful backup job does not prove that data can be restored.

## Backup types

- **Full:** copies all selected data; straightforward to restore but takes more time and space.
- **Incremental:** copies changes since the most recent backup of any type; efficient, but restore needs the full plus each required incremental set.
- **Differential:** copies changes since the last full backup; restore needs the full and latest differential, with growing differential size over time.

Use checksums or tool verification to detect corruption. Preserve ownership, permissions, ACLs, extended attributes, links, and timestamps when required by the workload.

## Archive and copy tools

`tar` packages files and directories; gzip or another compressor may reduce size:

```bash
tar -czf /backup/etc-$(date +%F).tar.gz /etc
tar -tzf /backup/etc-2026-12-31.tar.gz
```

For a more controlled archive, run from a directory to preserve relative paths:

```bash
cd / && sudo tar --acls --xattrs -czf /backup/etc-home.tar.gz etc home
```

Extract into a safe staging directory first when possible:

```bash
mkdir -p /tmp/restore-check
tar -xzf /backup/etc-home.tar.gz -C /tmp/restore-check
```

`rsync` efficiently copies changed files and can preserve metadata. A trailing slash on the source means copy the contents of that directory:

```bash
rsync -aHAX --numeric-ids /srv/data/ /backup/srv-data/
rsync -aHAX --dry-run /backup/srv-data/ /srv/data/
```

Review source and destination carefully. Options such as `--delete` can remove destination files and must be used only when that is intended.

## Filesystem and configuration recovery

Back up both data and the configuration needed to use it: mount definitions, service configuration, package lists, user/group information where appropriate, and encryption or recovery key procedures. Do not blindly overwrite a live system configuration during restore; compare and restore only the needed files.

Before restoring, confirm the target device, filesystem, ownership requirements, and available space. Restore into a temporary location or alternate path, verify content and permissions, then move it into service. Document the sequence and dependencies.

## Recovery testing checklist

1. Choose a representative file, directory, or service dataset.
2. Restore it to an isolated path or test host.
3. Verify checksums, expected ownership and permissions, and application readability.
4. Measure elapsed recovery time and compare it with the RTO.
5. Record what was missing or unclear and update the backup and restore procedure.

## Common mistakes

- Treating RAID or a snapshot as the only backup.
- Keeping every backup online with the source and no isolated copy.
- Omitting hidden files, metadata, databases, or configuration dependencies.
- Using an archive path layout that restores files into the wrong location.
- Never testing the restore process or losing encryption keys.