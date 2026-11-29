# DiskMissingFromHost

| Severity | Condition |
|----------|-----------|
| critical | a drive serial that reported SMART data in the last 7 days reports none now, while smartctl_exporter is up, sustained 10m |

**Signal**: `smartctl_device` from smartctl_exporter on the hypervisor, the only host that sees the physical drives. The rule compares serials seen in the last 7 days with serials seen now. It keys on the serial because `sdX` names move across reboots.

## Triage

1. **Confirm**: on the hypervisor, `lsblk -d -o NAME,MODEL,SERIAL`. The serial in the alert should be absent.
2. **When and how**: `journalctl -k | grep -iE 'ata[0-9]+|mpt'` around the time the alert started. A failed command followed by `softreset failed` and a link that never returns is a dead link: drive, cable or port. On a SAS HBA, look for the device being removed by the driver.
3. **What was on it**: map the serial to its consumer before touching hardware. For a passthrough member of a NAS pool, expect [ZfsPoolMemberNotOnline](zfs-pool-member-not-online.md) too and follow that runbook for the pool side.
4. **Cheap checks first, at the next case-open**: reseat both ends of the data cable, move the drive to a different cable and a different controller. A drive that works elsewhere condemns the original cable or port, not the drive.

## Do not

- **Reboot the host before fixing the VM config.** A VM with a passthrough disk that no longer exists fails to start.

## Planned removals

The alert fires for 7 days after any drive leaves, because a rule cannot tell a pulled drive from a dead one. Silence it in Alertmanager for 7 days when you remove a drive on purpose. That cost was chosen over a hard-coded drive count, which goes stale every time the hardware changes and then alerts on nothing or stays quiet on a real loss.

## Notes

- If smartctl_exporter itself is down, this alert is suppressed and `TargetDown` covers it.
