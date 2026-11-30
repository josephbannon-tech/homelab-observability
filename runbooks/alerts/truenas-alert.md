# TrueNasAlertCritical, TrueNasAlertWarning

| Alert | Severity | Condition |
|-------|----------|-----------|
| TrueNasAlertCritical | critical | an undismissed appliance alert at CRITICAL, ALERT or EMERGENCY, sustained 10m |
| TrueNasAlertWarning | warning | an undismissed appliance alert at WARNING or ERROR, sustained 30m |

**Signal**: a cron script on the storage appliance reads its own alert list every 5 minutes (`midclt call alert.list`) and writes one series per undismissed alert to the node_exporter textfile collector: `homelab_truenas_alert{level, klass, text}`. INFO and NOTICE are left out (task successes, "update available"). `text` is the first line of the alert, cut to 160 characters, so the notification says what the appliance said.

**Why it exists**: the appliance noticed a faulted pool member within two minutes and raised a CRITICAL alert. Its two alert services (mail and SNMP) were enabled and had nowhere to send, so the alert sat in the web UI for 38 hours. Specific rules now cover that fault ([zfs-pool-member-not-online](zfs-pool-member-not-online.md), [disk-missing-from-host](disk-missing-from-host.md)). This pair is the catch-all for everything else the appliance can flag and no rule here models: a failed replication or cron task, an expiring certificate, boot-pool trouble, a failed SMART test, a quota.

The alternative was a chat webhook configured as an alert service on the appliance. It delivers faster and needs no script. It was rejected because the alerts would bypass Alertmanager: no inhibition, no runbook link, no history in Prometheus, and a second copy of the webhook secret in a config that nothing watches for breakage.

## Triage

1. Read the whole alert, not the 160 characters: the appliance UI (bell icon), or `midclt call alert.list | jq '.[] | select(.dismissed | not) | {klass, level, formatted}'`.
2. `klass` names the appliance's alert class. Search the appliance documentation for it if it is unfamiliar; do not guess from the name.
3. Fix the cause. Most alerts clear themselves once the condition does, and the series leaves on the next run.
4. An alert that is understood and will not clear (a one-shot failure of a task that has since succeeded) is dismissed in the UI. Dismissing is the acknowledgement: a dismissed alert is no longer exported.

## One fault, one page

A pool fault raises the appliance's `VolumeStatus` alert and the ZFS rules together. `TrueNasAlertCritical` drops a `VolumeStatus` series while `ZfsPoolNotOnline` or `ZfsPoolMemberNotOnline` is firing for the same host, in the rule expression itself (`unless ... ALERTS{...}`), so the specific alert with the better runbook is the one that pages. If the ZFS rules are ever silent for a pool problem the appliance sees, this alert still fires: that is the point of a catch-all.

## Not covered

- Up to 15 minutes from the appliance raising an alert to the notification (5-minute read, 10-minute `for`). The specific rules are faster.
- An appliance that is down exports nothing. That is the NAS availability alerts' job.
- A script that has stopped: [HostStateStale](host-state-stale.md) watches its last-run stamp. The script exits without rewriting the file when the appliance API fails, so a broken read goes stale instead of reading as all clear.
