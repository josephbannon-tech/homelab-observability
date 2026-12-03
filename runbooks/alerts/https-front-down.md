# HttpsFrontDown, HttpsFrontCertExpiring

| Alert | Severity | Condition |
|-------|----------|-----------|
| HttpsFrontDown | warning | `homelab_https_front_up == 0`, or the check's last-run stamp older than 15m, for 10m |
| HttpsFrontCertExpiring | warning | `homelab_https_front_cert_days_left < 14` for 1h |

**Signal**: two services (the phone chat and the password vault) are reached through TLS fronts: `tailscale serve` rules on one VM that terminate HTTPS on the node's tailnet name and proxy to a NodePort. A script on that VM requests each front every 2 minutes and writes the result to the node_exporter textfile collector. The cluster's blackbox probes cover the backends only: a pod cannot resolve or reach a tailnet name.

**What it proves and what it does not**: a 1 means tailscaled is serving the rule, the certificate validates, and the backend answers through the front. The request is made from the VM to its own name, so it does not prove a phone off the LAN can reach the node. A tailnet-wide outage shows up in the Tailscale alerts, not here.

**Why a stale-check clause**: if the script or its timer stops, the last sample would keep reporting 1. The alert also fires when the last-run stamp is older than 15 minutes.

## Triage

1. On the VM: `tailscale serve status`. Each front is one rule. A missing rule is the usual cause after a Tailscale reinstall or a state reset: re-add it with `tailscale serve --bg --https=<port> http://<node>:<nodeport>`.
2. `systemctl status tailscaled`. Logged out or stopped: every front reads 0 at once.
3. Rule present, front 0, backend alert quiet: `curl -sv https://<name>:<port>/<path>` on the VM and read the TLS error. A certificate error leads to the next section.
4. Front 0 and the backend's own alert firing: the front is fine. Work the backend's runbook.
5. Stale stamp only: `systemctl status https-fronts-textfile.timer` and the service's last log lines.

## Certificate

tailscaled requests and renews the Let's Encrypt certificate itself, about 30 days before expiry. Under 14 days left means renewal is failing: check `journalctl -u tailscaled | grep -i cert`, and that HTTPS certificates are still enabled for the tailnet in the admin console. The vault's clients refuse an expired certificate outright, and they keep working from their offline copy until it is fixed.
