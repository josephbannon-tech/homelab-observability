# PimToolsSweepStale

| Severity | Condition |
|----------|-----------|
| warning | no clean background pass for 15m, held for 10m (a pass is due every 5m) |

**Signal**: `pim_tools_sweep_last_success_timestamp_seconds`, scraped from `/metrics` on the tool server. The server runs a background pass over each list of repeating jobs: a job ticked in a phone app is written straight to the CalDAV server and never passes through the tool server, so the pass is what reschedules it. The gauge is stamped only when every list was swept without error, and reads 0 until the first clean pass.

**Why a heartbeat when the service is already probed**: the pass can stop while everything else works. The first version of the loop died on its first exception (the CalDAV server not answering yet after a node reboot) and left no log line; `/health` stayed green and every chat tool call succeeded, because request handlers build their CalDAV client on their own path. A person found the fault days later. A loop stuck inside a CalDAV call that never returns would look the same. Only the age of the last clean pass shows either.

## Triage

1. Read the counters: `curl -s http://<tool-server>:8000/metrics`.
   - `pim_tools_sweep_failures_total` climbing: the loop is alive and failing. Go to step 2.
   - Neither counter moving: the loop is stuck or dead. Go to step 3.
   - No `/metrics` at all (401 or 404): the image is older than v0.13.1 and has no heartbeat. Check the pinned digest.
2. `kubectl -n pim logs deploy/pim-tools | grep -A8 sweep`. Two messages:
   - `sweep could not reach the store`: the CalDAV server is down or refusing the login. Check its pod and its own probe; the pass recovers by itself within 30 seconds of the server answering.
   - `sweep of <list> failed`: the server answers and one list is broken. A list named in `PIM_SWEEP_LISTS` that does not exist on the server gives this on every pass; so does a task whose stored properties the engine cannot parse (the traceback names it).
3. Restart the pod: `kubectl -n pim rollout restart deploy/pim-tools`. The service holds no state. Keep the logs from before the restart: a stuck loop is a defect to report.
4. After any fix, the gauge moves within one interval and the alert clears by itself.

## Impact

Jobs ticked on a phone are not rescheduled, a pause ticked on a phone is not released, and a pause with a return day does not end on that day. Each of these settles at the next chat read of the list, because reading a list runs the same pass on demand. No data is lost: the ticks are stored on the CalDAV server and the next pass acts on them.
