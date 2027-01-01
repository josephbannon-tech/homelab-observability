# TrivyOperatorDown, TrivyScansStale

| Alert | Severity | Condition |
|-------|----------|-----------|
| TrivyOperatorDown | warning | `up{job="trivy-operator"} == 0` (or absent) for 30m |
| TrivyScansStale | warning | the number of workloads with a vulnerability report is below half its 7-day high for 6h |

**Signal**: Trivy Operator scans every image the cluster runs and writes one `VulnerabilityReport` per container. The operator also serves the counts as metrics (`trivy_image_vulnerabilities`), built from the reports it can list at scrape time.

**Why two alerts**: the operator being up says nothing about scans finishing. Reports here live 24 hours and are then deleted and rescanned, so that each image is checked daily against the current vulnerability database. A scanner that has stopped producing reports therefore shows as reports expiring and not coming back, and within a day the dashboard reads zero findings. Zero is also what a clean cluster looks like. `TrivyScansStale` exists so that an empty dashboard cannot be mistaken for a clean one.

**Why a count and not a report age**: the operator exports no timestamp for a report. The count of workloads with a report is the closest thing it offers, and a normal daily rescan barely moves it (a low of 61 against 65 here), because each report is replaced within minutes of expiring.

## Triage

1. Is the operator running: `kubectl -n trivy-system get pods`. One pod, `1/1`.
   - `CrashLoopBackOff` or `OOMKilled`: `kubectl -n trivy-system logs deploy/trivy-operator --previous`. If it was killed for memory, raise the operator's limit: its usage grows with the number of reports.
   - Running, and `TrivyOperatorDown` fires anyway: the scrape is failing. Check the ServiceMonitor target on the Prometheus targets page, then the namespace's NetworkPolicy (the metrics port has to be reachable from the monitoring namespace).
2. Are reports being written: `kubectl get vulnerabilityreports -A --sort-by=.metadata.creationTimestamp | tail`. The newest should be under 24 hours old.
3. Are scan Jobs failing: `kubectl -n trivy-system get jobs,pods`. Scan Jobs are short-lived and are deleted when they finish, so an empty list is normal. A Job that stays, or pods in `Error`, is the lead:
   - `kubectl -n trivy-system logs <scan-pod> --all-containers`.
   - **`unable to initialize fs cache: cache may be in use by another process`**: several scan containers in one pod are sharing Trivy's on-disk cache, which admits one process. Seen here on every workload with more than one container. Fix: give Trivy a config file with `cache.backend: memory`.
   - **Database download errors (timeouts, `TOOMANYREQUESTS`)**: in standalone mode every scan Job pulls the vulnerability database. Check WAN alerts for the same period, then whether the namespace's egress policy still allows the registry that serves the database.
   - **`DeadlineExceeded`**: a large image ran past the scan timeout. Raise the timeout or the scan container's memory limit; a scan that is short of memory slows down long before it is killed.
   - **Image pull errors**: the scan pulls the image by the digest the workload runs. A tag deleted upstream, or a registry the egress policy does not allow, fails here while the workload itself keeps running from the node's cache.
4. Operator errors: `kubectl -n trivy-system logs deploy/trivy-operator | grep '"level":"error"' | tail`. `Reconciler error` lines name the workload whose scan could not be scheduled.
5. Force a rescan once the cause is fixed: delete the affected reports (`kubectl -n <ns> delete vulnerabilityreport <name>`) or restart the operator (`kubectl -n trivy-system rollout restart deploy/trivy-operator`). It recreates whatever is missing.

## Impact

No workload is affected: the scanner reads images and changes nothing. What is lost is the daily check, and with it `TrivyCriticalInOwnImage` and `TrivyExposedSecret`, which read the same metrics and go quiet with them.

## Bear in mind

- After an operator restart the metrics are empty until it has listed the reports again. The 30m and 6h holds cover this.
- A cluster that has lost half its workloads on purpose trips `TrivyScansStale` for up to seven days, until the high-water mark ages out. Silence it for that long.
- The concurrency limit of one scan Job is not strict: two at once have been seen. It is a check-then-create race in the operator and does no harm.
