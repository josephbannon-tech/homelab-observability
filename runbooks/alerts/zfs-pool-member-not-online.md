# ZfsPoolMemberNotOnline / ZfsPoolMemberErrors

| Alert | Severity | Condition |
|-------|----------|-----------|
| ZfsPoolMemberNotOnline | critical | any row of `zpool status` (pool, vdev or leaf) not ONLINE, sustained 5m |
| ZfsPoolMemberErrors | warning | read + write + checksum errors above 0 on a member that is still ONLINE, sustained 15m |

**Signal**: `homelab_zpool_vdev_online` and `homelab_zpool_vdev_errors`, written every 5 minutes by the host-state textfile script on the NAS, one series per row of `zpool status -p`. node_exporter's `node_zfs_zpool_state` reports the pool only, and a pool can stay ONLINE with a member FAULTED (see [alert-design.md](../../alerting/alert-design.md#pool-state-is-not-member-state)). This alert is the one that tells you redundancy is gone.

## Triage

1. **Which member**: `zpool status -v <pool>` on the NAS. The `vdev` label is the partition UUID ZFS shows. Map it to a drive: `readlink -f /dev/disk/by-partuuid/<uuid>`, then `lsblk -dn -o SERIAL <disk>`.
2. **Is the drive still on the bus?** The NAS is a VM with passthrough disks, so look on the hypervisor: `lsblk -d -o NAME,MODEL,SERIAL` and `dmesg -T | grep -iE 'ata[0-9]+|mpt'`. A drive that is gone there (expect [DiskMissingFromHost](disk-missing-from-host.md) as well) is a link, cable, port or drive fault. A drive still present with errors is the drive or its path under load.
3. **How exposed is the pool?** Single-parity RAIDZ1 with one member out has no redundancy. Check SMART on the surviving members before deciding how long the repair can wait.
4. **Second copy first**: confirm the last off-site run and, if the repair is not immediate, replicate the pool to other storage (`zfs send -R | zfs recv -u`, read-only on the degraded pool). It is the same read load as a scrub.
5. **Repair**: a drive that returns after reseating is brought back with `zpool online <pool> <member>` and resilvers only what it missed. A dead drive is replaced with `zpool replace`; attach the new drive on a free port first so the old member is never pulled early.

## Do not

- **Reboot the hypervisor to "see if it comes back".** A VM whose config names a passthrough disk that no longer exists will not start. Remove that disk from the VM config first, or fix the hardware.
- **`zpool clear` before the cause is known.** The counters are the evidence, and a cleared FAULTED member on a bad link faults again under load.

## ZfsPoolMemberErrors

Errors on an ONLINE member are what a member looks like shortly before it is faulted. Scrub, watch whether the count grows, check the drive's SMART data and the hypervisor log for link resets. Growing errors on one member point at that drive or its cable; errors across members point at the controller, cabling or RAM.

## Notes

- Both alerts depend on the host-state script running. If it stops, `HostStateStale` fires ([host-state-stale.md](host-state-stale.md)); treat that as "pool health unknown".
- During a replace or resilver the rows stay ONLINE unless a member is actually out, so a healthy resilver does not fire.
