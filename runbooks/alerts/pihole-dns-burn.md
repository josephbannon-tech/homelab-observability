# PiholeDnsBurnFast

| Alert | Severity | Condition |
|-------|----------|-----------|
| PiholeDnsBurnFast | critical | in-cluster DNS probe burn >14.4x on 1h+5m windows, sustained 2m, and the second vantage point has not been clean for the same 5m |
| [PiholeDnsClusterOnly](#piholednsclusteronly) | warning | in-cluster probe success below 90% over 5m while the second vantage point saw no failure, sustained 1m |
| [PiholeDnsSecondVantageDown](#piholednssecondvantagedown) | warning | no data from the second vantage point for 15m |

**Signal**: the blackbox `dns_pihole` probe performing a real `google.com` lookup against `192.168.0.205:53/udp`. This is the household-impacting signal: if it burns, every device on the LAN is failing to resolve names. (The probe queries a real name deliberately; an earlier version queried a synthetic name with no record, got NXDOMAIN forever, and was dead for nine days without anyone noticing.)

**Two vantage points**: the same lookup runs from two client addresses, the in-cluster blackbox exporter (job `blackbox-dns-pihole`, the SLI) and a blackbox exporter on another LAN host (job `blackbox-dns-pihole-jbvm02`). Pi-hole rate-limits per client address, and every pod leaves the cluster node with the node's address, so one noisy workload can get the in-cluster probe refused while the household resolves normally. The critical alert therefore needs both views to agree. The SLO and its burn rate are still computed from the in-cluster probe alone.

## Triage

1. **Confirm from another host**: `dig @192.168.0.205 +short google.com`.
2. **Scope it: one client or everyone?** If a single machine's DNS is broken while this probe is green (or the reverse), check per-client rate limiting first: Pi-hole's default 1000 queries/min per client answers REFUSED to **all** of that client's queries once tripped. `grep -i rate FTL.log`. A bulk download or a machine with no local DNS cache trips it.
3. **Service**: `systemctl status pihole-FTL` on JBDNS01. Remember it's an unprivileged LXC: its clock is host-managed and in-app NTP must stay off; a container restart from the host side is the recovery lever if SSH is unresponsive.
4. **Local resolution vs upstream forwarding**: if local names resolve but internet names fail, the fault is upstream. Check the Pi-hole admin UI's upstream servers and FTL's upstream error counters. **High blocked-query volume is never the cause**: blocked queries are answered locally and don't touch the WAN; look at `queries_forwarded` and upstream failures instead.
5. **Upstream/WAN**: TCP forward failures to both upstreams simultaneously is the WAN-outage fingerprint, not a Pi-hole fault. Check the router/modem's event log (DOCSIS T3 timeouts and re-registrations in this estate's case) before touching DNS config.

## Bear in mind

DNS is the dependency of everything else here; during a real DNS outage other alerts fan out. Fix DNS first and let the rest resolve, and be aware the LAN keeps limping on client caches for a few minutes, so user reports lag the probe.

If this alert fires while `PiholeDnsSecondVantageDown` is also firing, it rests on the in-cluster probe alone. Do step 1 before believing it.

## PiholeDnsClusterOnly

**Signal**: lookups from the cluster node fail and lookups from the second vantage point do not. The household is fine. Pods are not: image pulls, webhooks and outbound calls fail until it clears.

1. On JBDNS01: `grep -i rate-limiting /var/log/pihole/FTL.log | tail`. A line naming the cluster node's address is the answer. Pi-hole lifts the block by itself once the client stays under the limit for a full interval.
2. Find the workload: Pi-hole query log filtered to the node's address, top domains over the window. Many distinct names in a short time points at a crawler-like job (the first occurrence was a password vault fetching a site icon for each of 260 imported entries).
3. No rate-limit line: the fault is on the path from the node. `dig @192.168.0.205 google.com` on the node itself, then CoreDNS: `kubectl -n kube-system logs deploy/coredns --tail=50`.

Fix the workload, not the limit. The limit is what keeps one looping client from taking the resolver away from everyone else.

## PiholeDnsSecondVantageDown

**Signal**: Prometheus gets no `probe_success` for job `blackbox-dns-pihole-jbvm02`. No user impact. The cost is that `PiholeDnsBurnFast` is back to one vantage point and can page falsely.

1. On the probing host: `systemctl status prometheus-blackbox-exporter`.
2. `curl 'http://192.168.0.203:9115/probe?module=dns_pihole&target=192.168.0.205:53'` from the cluster node. `probe_success 1` with the alert still firing means Prometheus cannot reach port 9115: check the Probe object and any new firewall rule on the host.
3. A 400 naming an unknown module means the host's blackbox config lost `dns_pihole`. It is defined on that host, not in the cluster chart, and the two definitions must stay identical.
