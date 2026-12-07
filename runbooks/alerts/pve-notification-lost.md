# PveNotificationLost

| Alert | Severity | Condition |
|-------|----------|-----------|
| PveNotificationLost | warning | `homelab_pve_notification_failed_24h > 0`: Proxmox failed to send at least one notification in the last 24 hours |

**Signal**: the host-state textfile script on the hypervisor counts journal lines of the form ``could not notify via target `name`: ...`` over a trailing 24 hours, one series per target. Proxmox writes that line when a notification target rejects or cannot be reached, and does nothing else about it.

**Why it exists**: a weekly backup run failed for two containers. Proxmox raised the failure notice, the Discord webhook answered HTTP 400, and the only trace was a line in the task log. The backup failure was found a day later by its heartbeat alert. The notification path had been tested, but only with a short message.

**What this alert is and is not**: it says a message was lost. It does not say what the message was. The event behind it is still unread until step 2 is done. The alert reaches the same channel through Alertmanager, a sender that shares nothing with Proxmox's webhook target except the channel.

## Triage

1. When and why: `journalctl --since=-24h | grep 'could not notify via target'`. The line carries the target name and the error.
2. What was lost: `grep -rl 'could not notify' /var/log/pve/tasks/`, newest file. The task log above that line is the event (for a backup job, the per-guest results). Deal with that event first.
3. Then the cause, by error:
   - **`http status: 400` from a Discord webhook**: the body passed 2000 characters. Discord rejects the whole message. Proxmox's stock backup template embeds every guest's log, so one failing guest in a job of eight is enough. Fix: a short override in `/etc/pve/notification-templates/default/` (job error, one line per guest, no logs).
   - **`401` or `404`**: the webhook was deleted or its token rotated. The token lives in `/etc/pve/priv/notifications.cfg`.
   - **Timeout or DNS error**: the hypervisor's own resolver or the WAN. Check whether WAN alerts fired at the same time.
4. Prove the fix with a message of realistic size, not the built-in test: `pvesh create /cluster/notifications/targets/<name>/test` sends two lines and passes with the fault still in place. Re-run the job that failed, or a small one that uses the same template.

## Clearing

The count is a trailing window, so the alert resolves by itself 24 hours after the last failed send. There is nothing to reset. A second failure inside the window keeps it firing and raises the value.

## Bear in mind

- Only notifications at warning, error or unknown severity are routed to the webhook here. Informational ones (package updates) never reach it and cannot trip this.
- The script matches the start of the journal message. A shell command that merely quotes the phrase (a `grep` run under `sudo` is logged with its arguments) is not counted.
