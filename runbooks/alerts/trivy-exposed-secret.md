# TrivyExposedSecret

| Severity | Condition |
|----------|-----------|
| warning | `sum by (namespace, resource_name, container_name) (trivy_image_exposedsecrets) > 0` for 15m |

**Signal**: alongside the vulnerability scan, Trivy searches each image's filesystem layers for things shaped like credentials (private keys, cloud access keys, tokens with a known prefix) and writes an `ExposedSecretReport` per container. The baseline on this cluster is zero across every image, which is why any finding alerts, whatever its severity.

**What it does not cover**: Kubernetes Secrets, environment variables and mounted volumes. It reads the image as published. A secret found here is readable by anyone who can pull the image.

## Triage

1. Which image and what was matched:

   ```bash
   kubectl get exposedsecretreports -A \
     -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,IMAGE:.report.artifact.repository,CRIT:.report.summary.criticalCount,HIGH:.report.summary.highCount \
     | awk 'NR==1 || $4+$5 > 0'
   kubectl -n <ns> get exposedsecretreport <name> \
     -o jsonpath='{range .report.secrets[*]}{.severity}{"\t"}{.ruleID}{"\t"}{.target}{"\n"}{end}'
   ```

   `target` is the file inside the image and `ruleID` is the pattern that matched. The report masks the matched value.
2. Whose image is it:
   - **Built here** (`ghcr.io/<owner>/...`): treat the credential as disclosed. Go to step 3.
   - **Third party**: almost always a test fixture or an example key shipped in a dependency (a `tests/` directory, a documentation sample). Read the path. If it is a fixture, record the image and rule in the triage notes and silence that series; if it looks live, report it upstream.
3. For an image built here, in this order:
   1. Revoke or rotate the credential at its issuer. Do this first: the image is public and deleting it does not recall copies already pulled.
   2. Find how it got in. The usual routes are a `COPY . .` that swept up a local `.env` or key file, and a build argument or `RUN` line that wrote a token into a layer. A file deleted in a later layer is still present in the earlier one.
   3. Fix the Dockerfile (a `.dockerignore`, a build secret mount in place of a build argument), rebuild, and move the workload to the new digest.
   4. Delete the affected image versions from the registry.
4. The alert clears when the workload runs an image whose report is clean. Reports are rescanned every 24 hours; to check sooner, delete the report and the operator rescans at once.

## Bear in mind

- A false positive on a built-here image is still worth removing from the image: it will otherwise hold this alert open and hide the next real one.
- The CI build gate scans for vulnerabilities, not secrets. This alert is the only check on image contents for credentials.
