# security-pipeline

🇷🇺 [Русская версия](README_RUS.md)

Reusable GitHub Actions workflow that scans a repository for secrets, IaC misconfigurations and vulnerable dependencies, and a list of Zot images for vulnerabilities, with gitleaks, kics, checkov and trivy.

The scanners run from signed images in Zot, on the `["self-hosted","homelab"]` runner, without docker. By default they only report: the job stays green until you ask it to fail.

## What it runs

| Tool          | Finds                                          | Gate counts                                         |
| ------------- | ---------------------------------------------- | --------------------------------------------------- |
| `gitleaks`    | secrets in the working tree (not in history)   | every finding                                       |
| `kics`        | IaC misconfigurations                          | findings at or above `severity-threshold`           |
| `checkov`     | IaC misconfigurations                          | every failed check                                  |
| `trivy fs`    | vulnerable dependencies in lockfiles (SCA)     | fixable findings at or above `severity-threshold`   |
| `trivy image` | vulnerable packages in the listed Zot images   | fixable findings at or above `severity-threshold`   |

Secrets are gitleaks only: kics and checkov have secret scanning turned off. `trivy fs` and `trivy image` are off by default: set `disable-trivy-fs: false` in a repository with lockfiles, `disable-trivy-image: false` and `images-for-scan` to scan images.

## Quick start

```yaml
name: security
on:
  push: { branches: [main] }
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  security:
    if: github.event.pull_request.head.repo.fork != true
    uses: as-platform/security-pipeline/.github/workflows/security-pipeline.yml@main
    secrets:
      zot-user: ${{ secrets.ZOT_USER }}
      zot-password: ${{ secrets.ZOT_PASSWORD }}
```

The repository needs access to the runner group and the secrets `ZOT_USER` and `ZOT_PASSWORD`. Pass them explicitly, never with `secrets: inherit`. To run only by hand, keep `workflow_dispatch` as the single trigger.

## Inputs

| Input                                                    | Default                      | Meaning                                                          |
| -------------------------------------------------------- | ---------------------------- | ---------------------------------------------------------------- |
| `runner`                                                 | `["self-hosted","homelab"]`  | JSON array of `runs-on` labels                                   |
| `timeout-minutes`                                        | `30`                         | job timeout                                                      |
| `repository`, `ref`                                      | the calling repository       | scan another public repository                                   |
| `artifact-name`                                          | `security-pipeline-reports`  | name of the artifact with the reports                            |
| `severity-threshold`                                     | `HIGH`                       | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` or `INFO`; kics, trivy fs and trivy image |
| `disable-gitleaks`, `disable-kics`, `disable-checkov`    | `false`                      | skip a tool                                                      |
| `disable-trivy-fs`                                       | `true`                       | `false` turns trivy fs on                                        |
| `disable-trivy-image`                                    | `true`                       | `false` turns trivy image on                                     |
| `images-for-scan`                                        | empty                        | images for trivy image, rules below                              |
| `raise-failure`                                          | `false`                      | fail the job when a tool errors or has gated findings            |
| `gitleaks-raise-failure`, `kics-raise-failure`, `checkov-raise-failure`, `trivy-fs-raise-failure`, `trivy-image-raise-failure` | `false` | the same for one tool                  |
| `image-gitleaks`, `image-kics`, `image-checkov`, `image-trivy` | pinned                 | image pin, see [Image pins](#image-pins)                         |

Secrets `zot-user` and `zot-password` are required: a Zot user that can read `golden/**`, `mirror/**` and the Zot repositories listed in `images-for-scan`.

Outputs: `results` (JSON per tool, keys `gitleaks`, `kics`, `checkov`, `trivy_fs`, `trivy_image`, with `status` `ok`, `error` or `skipped`, `findings`, `gated`, `incomplete`, `raise`) and `verdict` (`pass` or `fail`). Read them in a later job with `fromJSON(needs.<job>.outputs.results)`. `trivy_image` is one entry for the whole list: the split per image is only in the artifact and the log.

To scan images, add this to the job above:

```yaml
    with:
      disable-trivy-image: false
      images-for-scan: |
        zot.homelab/golden/runtime:go@sha256:<digest>
        zot.homelab/cache/app:1.4.0@sha256:<digest>
```

Rules for `images-for-scan`:

- Entries are `zot.homelab/<path>[:<tag>]@sha256:<digest>`, separated by spaces or new lines. Other registries are rejected. The tag is only a label: the image is pulled by `<path>@<digest>`.
- At most 10 images (a repeated image counts once), 2 GiB compressed per image and 8 GiB in total. From a multi-platform index the `linux/amd64` image is taken. The architecture of a single manifest is not checked, so an image of another architecture is scanned as it is.
- An empty list, a bad entry or more than 10 images makes `trivy_image` an `error`, never a skip, and the job stays green unless a raise switch is set. With `disable-trivy-image: true` the list is ignored and a warning says so.
- A failed image (`fetch failed`, `not a container image` such as a Helm chart or a signature, `no linux/amd64 image`, `too large`, `size mismatch`, `scan failed`, `timeout`, `java db required`, `invalid report`, `not an image artifact`, `skopeo missing`) makes `trivy_image` an `error` too, but the other images of the list are still scanned and counted. The reason per image is in the artifact and the log.
- An image can take up to 5 minutes to download and 6 to scan: raise `timeout-minutes` for long lists.
- Put a list of heavy images into a separate call with the other tools off: in a test run the pod peaked at 5.79 GB of its 6Gi memory limit.

## How the gate works

- A tool is `ok` when the scanner exits with 0 and its report is valid. Anything else is `error`, never "0 findings".
- The job fails only when `raise-failure` (or the switch of that tool) is set and the tool has an `error` or gated findings.
- A broken pin, a failed `cosign verify`, pull or logout always fails the job.
- checkov OSS has no severity, so every failed check counts. Start blocking mode with `kics-raise-failure: true`.
- `incomplete` is how many parts a scanner could not read. It only warns.
- `raise-failure` includes `trivy_fs` and `trivy_image` only when they are enabled. Without a lockfile `trivy_fs` is `ok` with 0 findings and a warning, so `ok` does not mean clean.
- `trivy_image` is `ok` only when its canary check passes (a built-in Debian image with an outdated package must be flagged), the list is valid and every image is scanned. `incomplete` counts images with an unknown or end-of-life OS.
- trivy gates a vulnerability only when it has a fix: unfixed ones are in `findings` and in the report, not in `gated`.
- Trivy DB age in whole hours: above 72 is a warning, above 168 is `status: error` with no fallback to the public registry, a DB dated more than 1 hour in the future is `status: error` too. `trivy fs` and `trivy image` share one DB per job.

## Reports

The artifact is kept for 7 days and has `gitleaks.json`, `kics/kics.json`, `checkov.json`, `trivy_fs.json` and `trivy_image.json` (`Images`: per image `Ref`, `Status`, `Reason`, the OS and the vulnerabilities). Reports are rebuilt from a list of allowed fields, so secret values and source text are dropped, and the `ENV`, history and labels of an image never reach the report. File and resource names are still visible, and the artifact of a public repository can be downloaded by any signed-in GitHub user.

## Security

- The workflow runs only on `push`, `pull_request`, `workflow_dispatch`, `schedule` and `merge_group`; any other event fails it. Fork pull requests get no secrets, so guard the job as in the example.
- Zot credentials exist only while the images are pulled (scanner images and `images-for-scan`) and the host `trivy` downloads the DB, and are removed before the scans. The list takes only Zot, so the credentials never go anywhere else.
- The `gitleaks`, `kics`, `checkov` and `trivy fs` containers mount the workspace read-only and their own output directory read-write, `trivy fs` also the DB and its canary directory read-only. `trivy image` does not get the workspace: each image and the canary are scanned in a new container with the image directory, the DB and the trivy config with the ignore file read-only, an output directory and a `/tmp` of that image read-write. A container is not isolated otherwise, see Limitations.
- `.checkov.yaml` and `kics.config` of the scanned repository are ignored: they can run code or swap the queries. `.gitleaks.toml` is honoured.
- Inline suppressions (`#checkov:skip`, `# kics-scan ignore-line`, `gitleaks:allow`) work, so review them like code.
- `trivy fs` scans offline: the DB (about 1.8 GB unpacked) is downloaded by `trivy` on the runner host, which must have it installed, before the logout from the Zot mirror, or from the public registry only when the mirror download fails or its DB is unusable. The DB signature is not checked. `trivy.yaml` of the scanned repository is ignored, its `.trivyignore` is honoured and hides findings silently, so put it under CODEOWNERS.
- Scanning a repository you do not control through `repository` is best effort: the scanners still parse its files.
- The images of `images-for-scan` are never run or unpacked on the host. They are saved as compressed OCI directories before the logout and `trivy image` reads them from disk, with the DB from the host. The list is not derived from the scanned files. In a `pull_request` run from the same repository the pull request sets both the list and `.trivyignore`.
- The `.trivyignore` of the calling repository is applied to image scans and hides findings silently, so put it under CODEOWNERS. It is not applied when `repository` is set.

## Image pins

The defaults are `zot.homelab/golden/<tool>:<date>-<sha>@sha256:<digest>` in `.github/workflows/security-pipeline.yml`. Each one is checked against a regular expression and verified with `common/image/cosign.pub` before the pull. Renovate cannot see Zot, so bump by hand: `skopeo inspect` for the digest, `cosign verify --key common/image/cosign.pub --insecure-ignore-tlog=true <repo>@<digest>`, then a pull request.

## Limitations

- gitleaks scans the working tree only. For the history use [`ci-templates/security.yml`](https://github.com/as-platform/ci-templates), and call one of the two workflows in a repository, not both.
- There is no network isolation, only scanner flags keep them offline: `trivy fs` and `trivy image` run with `--offline-scan` and `--skip-db-update` and read the DB from disk; `trivy image` also reads the image from disk. `--network none` is passed, but on the runner it does not create a separate network namespace: the container still sees the network of the pod and `eth0`, so only the flags keep the scan offline, and this is not verified at runtime.
- A scan container shares the PID namespace of the runner job: it sees the step process and its parent and can read the environment of the parent. A write through `/proc/<pid>/root` does not reach the host and `$RUNNER_TEMP` is not mounted. It runs as the unprivileged runner user, root only inside its user namespace. All scanners use the same `buildah run` scheme.
- `trivy fs` does not read JAR, WAR and EAR files and reads `pom.xml` without its parent and BOM, so those parts count as `incomplete`.
- `trivy image` does not support Java: an image with a JAR file fails the scan, so that image is `error` with the reason `java db required`.
- Signatures of the images in `images-for-scan` are not verified. A forged image can hide its packages: `ok` with 0 recognised packages gives a warning and is not proof that the image is clean.
- `trivy image` takes images only from Zot, at most 10 per call, and is meant for `linux/amd64`.
- `image-build.yml` of `golden-images` gates at build time with `.trivyignore` and `--ignore-unfixed`. `trivy image` rescans the pinned image against a fresh DB, so a golden image can have `gated > 0` after a green build.
- `ci-templates/security.yml` also runs `trivy fs` (vulnerabilities, secrets, misconfigurations): call one of the two workflows, not both.
- Only public repositories can be scanned through `repository`. A monorepo sub directory cannot be scanned alone.
- The Zot user can also write to Zot: connect only repositories you trust.

## Examples

- `examples/lvl_2_base.yml`: soft mode on push, pull request and manual run
- `examples/lvl_5_blocking.yml`: `raise-failure: true` and a deploy job that waits for the gate
- `examples/scan_external_repo.yml`: manual scan of another public repository

## Related repositories

- [`ci-templates`](https://github.com/as-platform/ci-templates): `zot-login` and the service workflows
- [`golden-images`](https://github.com/as-platform/golden-images): builds and signs the scanner images
- [`runner-smoke`](https://github.com/as-platform/runner-smoke): end to end checks of this pipeline
- [`k3s`](https://github.com/as-platform/k3s): GitOps repository with the runner and Zot

## License

MIT, see [`LICENSE`](LICENSE).
