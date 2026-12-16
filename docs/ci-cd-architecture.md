# Continuous integration and staging delivery

The [CI workflow](../.github/workflows/ci.yml) runs on pull requests, pushes to `main`, and merge queue groups. It uses a read-only repository token and pins actions to specific commits.

| Job | Checks |
| --- | --- |
| Java tests | Run each Spring Boot service's Maven test suite with Java 21. Cache dependencies using its `pom.xml`. |
| Go tests | Run the notification worker's Go tests with the version in `go.mod`. Cache dependencies and build outputs using `go.sum`. |
| Frontend tests and build | Install from the lockfile with Node.js 24, run Vitest, type-check with TypeScript, and build the Vite bundle. Cache npm downloads using `package-lock.json`. |
| Compose configuration | Validate the base stack, test profile, and both development overrides using `.env.example`. |
| Security scans | Scan dependency manifests with Trivy and reachable Git history with Gitleaks. |
| PostgreSQL and RabbitMQ integration | Build and scan all four application images. Verify gateway routes, monitor CRUD, incident lifecycle, event persistence, broker recovery, duplicate handling, and webhook delivery. |
| CI Gate | Report success only when every upstream job succeeds, including the integration job. |

## Required check on `main`

Use the GitHub Actions check named `CI Gate` as the required status check for `main`. To configure it on a new repository or fork, get one successful CI run, then open **Settings → Rules → Rulesets** and add it to an active branch ruleset for `main`. Require a pull request before merging and select GitHub Actions as the check source. [GitHub troubleshooting for required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

If a job fails, open the individual job for its logs. The integration job also prints recent Compose logs on failure and removes the test volumes during cleanup.

## Image publication

After `CI Gate` passes on a push to `main`, the [publishing workflow](../.github/workflows/publish.yml) uses [Buildx Bake](../docker-bake.hcl) to build Linux `amd64` images. Each image has its own GitHub Actions layer cache. The publisher authenticates to GHCR using the repository's `GITHUB_TOKEN`.

| Component | GHCR image |
| --- | --- |
| Monitor service | `ghcr.io/khalilprog/opspilot-monitor` |
| Incident service | `ghcr.io/khalilprog/opspilot-incident` |
| Notification service | `ghcr.io/khalilprog/opspilot-notification` |
| Frontend and Nginx | `ghcr.io/khalilprog/opspilot-frontend` |

The publisher tags each image with `sha-<full-commit-sha>`. It verifies all four digests in GHCR and records the `image@sha256:…` references in the job summary and the `image-manifest` artifact. Use those digest references when selecting an exact build.

Before authenticating to GHCR, the workflow builds into a temporary registry on the runner and scans all four exact candidate digests. The registry copy preserves the BuildKit SBOM and provenance attestations attached to each image index. See the [vulnerability policy](vulnerability-policy.md) for thresholds and report locations.

To publish a version, push a `vMAJOR.MINOR.PATCH` Git tag for a commit whose `main` CI run has finished publishing. The [release tagging workflow](../.github/workflows/release.yml) reads the retained manifest from that run and adds the version tag to the same four digests. If the source run is still publishing or its artifact has expired, rerun the relevant workflow as appropriate and then rerun release tagging.

## Staging delivery

```mermaid
flowchart LR
    A[Main push] --> B[CI Gate]
    B --> C[Scan and publish four images]
    C --> D[Verify GHCR digests and upload manifest]
    D --> E[Dispatch CI run ID]
    E --> F[Private hosted validation]
    F --> G[Self-hosted staging runner]
    G --> H[Compose update and verification]
    H --> I[Record verified release]
```

The [dispatch workflow](../.github/workflows/dispatch-staging.yml) runs separately after CI completes. Only a successful push to this repository's `main` qualifies. It checks the CI Gate and publication job results and the retained manifest for that SHA. It checks out no source code and sends only the public run ID to a private workflow on its main branch. Pull requests, merge groups and release tags cannot request staging through this path. A dispatch failure is reported separately from CI and image publication.

On a GitHub-hosted runner, the private workflow independently checks the run's origin, job results and current public main SHA. It verifies the GitHub artifact checksum, commit, policy and exact four GHCR references. A missing or expired artifact stops delivery. The [staging Compose overlay](../compose.staging.yml) takes the validated digest references for the gateway, monitor, incident and notification services. The authenticated staging runner uses the installed Compose configuration and host-managed credentials. It pulls images without rebuilding them or recreating PostgreSQL and RabbitMQ.

### Configuration

Merge the private deployment workflow first. Protect main and restrict the public `staging-dispatch` and private `staging` environments to their respective main branches. Restrict the staging runner to trusted private workflows. Review changes to deployment workflows and scripts. An environment requiring manual approval will pause delivery.

| Setting | Location | Scope |
| --- | --- | --- |
| `STAGING_DEPLOY_REPOSITORY` | Public environment variable in `staging-dispatch` | Target repository in owner/repository form |
| `STAGING_DISPATCH_TOKEN` | Public environment secret in `staging-dispatch` | Fine-grained token with Actions read and write for the deployment repository only |
| `PUBLISHER_READ_TOKEN` | Private Actions secret | Fine-grained token with Actions read and Contents read for this public repository |

The public workflow's built-in token needs Actions read. The private checkout uses Contents read. Keep registry read access and runtime secrets on the staging host. Never include credentials in artifacts, command arguments or workflow inputs.

### Verification and recovery

1. Follow the main push in **Actions → CI**. Check the publication summary and retained `image-manifest` artifact.
2. Follow **Dispatch staging**. Its success means the request was accepted. Only the private deployment result confirms staging health.
3. In the private workflow, verify that the run ID and source SHA match. Success requires six healthy running containers, matching application image references and IDs, and the [gateway and API smoke checks](../scripts/smoke-test.sh). The host records the verified release only after these checks pass.
4. For a manual retry, open **Deploy staging** in the private repository, select main and supply the successful public CI run ID for the current main SHA. The same validation applies. Follow the private runbook for host checks.

If dispatch fails, check the target variable, workflow availability and token scope. If validation fails, check main for a newer publication and confirm artifact retention. A failed deployment keeps the previous success record. Containers may have changed, so inspect their actual state before retrying. Recovery is manual. Automatic rollback is outside this phase.
