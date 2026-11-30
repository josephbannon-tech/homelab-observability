# PimToolsRecipesDown

| Severity | Condition |
|----------|-----------|
| warning | `/health` failing for 10m (probe every 60s) |

**Signal**: a blackbox HTTP probe of `/health` on the recipes tool server. This instance of the tool server runs as a systemd service on a VM outside the cluster, next to the files it serves, and the chat's brain reaches it over MCP. `/health` needs no bearer token, so the probe carries no secret.

**Why a probe when the unit is already watched**: [SystemdUnitFailed](systemd-unit-failed.md) catches a crash. A process that is alive, holds its port and answers nothing is `active (running)` to systemd. The probe asks the question a caller asks.

## Triage

1. On the host: `systemctl status pim-tools-recipes` and `journalctl -u pim-tools-recipes -n 50`.
2. `curl -s -m 5 http://localhost:9083/health`. A hang here with the unit active is the case this alert exists for: restart the unit, and keep the journal if it recurs.
3. Answers locally and fails from the cluster: a firewall or bind-address change on the host. The service must listen on the LAN address, not only loopback.
4. The unit is sandboxed (`ProtectSystem=strict`). After moving the recipe folder or the virtualenv, a path the unit may not read looks like a start failure, not a hang.

## Impact

The chat cannot search recipes, read the week's plan or push ingredients to the shopping list. The calendar and task tools are a different server and keep working. No data is at risk: the recipes are files on disk and the shopping list lives in the CalDAV store.
