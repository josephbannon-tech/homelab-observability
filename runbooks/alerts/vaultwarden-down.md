# VaultwardenDown

| Alert | Severity | Condition |
|-------|----------|-----------|
| VaultwardenDown | warning | `probe_success{job="blackbox-vaultwarden"} == 0` for 10m |

**Signal**: a blackbox HTTP probe of Vaultwarden's `/alive` on the Service, from inside the cluster. Warning, not critical: every Bitwarden client keeps an encrypted offline copy, so existing passwords still fill while the server is down. What stops is saving, syncing and logging in on a new device.

**What the probe does not see**: clients reach the vault through an HTTPS front outside the cluster. The probe skips that leg, so "vault healthy, front down" does not fire this alert. If the phone app cannot sync and this alert is quiet, check the front first.

**Probe path**: the vault's NetworkPolicy admits the blackbox exporter pod and one LAN host. The probe therefore targets the Service name, not the NodePort like the other service probes. A probe moved to the NodePort fails with the vault healthy.

## Triage

1. `kubectl -n vaultwarden get pods,svc,networkpolicy`. Pod not Ready: go to 2. Pod Ready and the probe failing: go to 4.
2. `kubectl -n vaultwarden logs deploy/vaultwarden --tail=50`. Since 1.37.5 an invalid setting stops startup with an error naming the option, so a crash loop right after an image or manifest change is usually that. Roll the change back in Git.
3. `kubectl -n vaultwarden describe pod -l app=vaultwarden`. A missing `vaultwarden-domain` Secret (the SealedSecret did not unseal) keeps the container in `CreateContainerConfigError`. Storage: the database is on a local-path PVC; if the node's data disk filled, `PersistentVolumeUsageHigh` fires too.
4. Policy or labels: the NetworkPolicy matches the exporter by `app.kubernetes.io/name=prometheus-blackbox-exporter` in namespace `monitoring`. A chart bump that renames that label locks the probe out. Compare with `kubectl -n monitoring get pods --show-labels`.

## Do not

- Do not delete the PVC or the namespace to "start clean". The PVC is the vault. A new database also has new server keys, and every client then needs a fresh login.
- Do not turn the admin panel on to investigate. It is off by design and the logs carry the same information.

## Restore

Nightly archive on the NAS (SQLite online backup, integrity-checked, with a heartbeat under `BackupHeartbeatStale`), and the newest archive off-site. Restore: scale the Deployment to zero, replace the contents of the PVC with the archive, scale to one. The restore runbook joins [homelab-runbooks](https://github.com/josephbannon-tech/homelab-runbooks) once it has been rehearsed.
