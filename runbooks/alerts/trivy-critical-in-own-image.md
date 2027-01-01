# TrivyCriticalInOwnImage

| Severity | Condition |
|----------|-----------|
| warning | `trivy_image_vulnerabilities{severity="Critical", image_registry="ghcr.io", image_repository=~"<owner>/.*"} > 0` for 24h |

**Signal**: the count of Critical vulnerabilities Trivy Operator finds in a running image that was built here. Third-party images are left out on purpose.

**Why only images built here**: an alert should ask for an action. For an upstream image the action is "wait for a release, then bump the tag", and the dependency bot already raises that bump as a pull request, so a count of upstream CVEs goes to the dashboard and not to a pager. For an image built here the action is a rebuild, and nobody else will do it.

**Why it fires on an image that passed CI**: the build pipeline refuses to push an image with a fixable Critical or High. That gate runs on build day. The vulnerability database keeps learning after that, and a digest-pinned image does not change. This alert is the runtime half of the gate: the same scanner, run daily against what is deployed.

**Why 24h**: reports are replaced once a day. The hold gives a scheduled rebuild and its digest bump one cycle to land before anyone is told.

## Triage

1. Which image, and is there a fix:

   ```bash
   kubectl get vulnerabilityreports -A \
     -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,IMAGE:.report.artifact.repository,TAG:.report.artifact.tag,CRIT:.report.summary.criticalCount \
     | grep '<owner>/'
   kubectl -n <ns> get vulnerabilityreport <name> \
     -o jsonpath='{range .report.vulnerabilities[?(@.severity=="CRITICAL")]}{.vulnerabilityID}{"\t"}{.resource}{"\t"}{.installedVersion}{"\t"}{.fixedVersion}{"\n"}{end}'
   ```

   The last column is the fixed version. Empty means no fix has been released.
2. **A fix exists, in an OS package** (the package is from the base image): rebuild. A Dockerfile that runs the distribution's upgrade at build time picks the fix up from a plain rebuild on the current base; one that does not needs its base image digest moved first. Where the image workflow has a manual trigger (`workflow_dispatch`), run it by hand instead of waiting for the weekly scheduled build.
3. **A fix exists, in a language dependency**: bump it in the lockfile or requirements, then build through the normal pull request. The CI gate will refuse the image until the bump is right.
4. **No fix exists**: read the advisory. If the vulnerable code is not reachable in this image (a library function never called, a tool never run), record the CVE and the reasoning in the triage notes and silence the alert for that series with an expiry. If it is reachable, take the package out of the image or take the workload down: the images built here are small enough that both are options.
5. After the rebuild, move the workload to the new digest. The manifests pin `tag@sha256:...`, so a new build changes nothing on the cluster until the pin moves; the dependency bot raises that pull request, or edit the digest by hand.
6. Confirm: the new pod's image ID is the new digest, and its report shows zero. The operator scans a new ReplicaSet within minutes of rollout, so there is no need to wait for the daily pass.

## Bear in mind

- Step 5 is the one that gets missed. A rebuilt image in the registry with the old digest still pinned leaves the alert firing, correctly.
- The CI gate and this alert can disagree for a day: the gate ignores vulnerabilities with no fix, and this alert counts them. Step 4 is the handling for that case.
- The metric's `image_tag` label reads `latest` for an image pinned as `latest@sha256:...`. The digest label is the identity; compare that.
- If `TrivyScansStale` or `TrivyOperatorDown` is also firing, this alert is reading old or missing data. Fix the scanner first.
