# security-pipeline

🇷🇺 [Русская версия](README_RUS.md)

Reusable GitHub Actions workflow that scans a repository for secrets, IaC misconfigurations and vulnerable dependencies, and container images for vulnerabilities, on a self-hosted runner without docker.

| Tool        | Finds                                        | Default |
| ----------- | -------------------------------------------- | ------- |
| gitleaks    | secrets in the working tree, not in history  | on      |
| kics        | IaC misconfigurations                        | on      |
| checkov     | IaC misconfigurations                        | on      |
| trivy fs    | vulnerable dependencies in lockfiles         | off     |
| trivy image | vulnerable packages in the listed Zot images | off     |

By default the tools only report: the job stays green until you ask it to fail. Setup errors, such as a bad image signature, a failed Zot login or an unsupported event, always fail it.

## Repository structure

```text
.
├── .github
│   ├── workflows
│   │   └── security-pipeline.yml
│   └── actionlint.yaml
├── common
│   ├── fetch_images
│   │   └── action.yml
│   ├── image
│   │   ├── action.yml
│   │   └── cosign.pub
│   ├── logout
│   │   └── action.yml
│   ├── prepare
│   │   └── action.yml
│   ├── quality_gate
│   │   └── action.yml
│   └── trivy_db
│       └── action.yml
├── examples
│   ├── lvl_2_base.yml
│   ├── lvl_5_blocking.yml
│   └── scan_external_repo.yml
├── tools
│   ├── SAST
│   │   ├── IAC
│   │   │   ├── checkov
│   │   │   │   └── action.yml
│   │   │   └── kics
│   │   │       └── action.yml
│   │   └── SECRETS
│   │       └── gitleaks
│   │           └── action.yml
│   ├── SCA
│   │   └── trivy_fs
│   │       └── action.yml
│   └── SCA_CONTAINERS
│       └── trivy_image
│           └── action.yml
├── LICENSE
├── README_RUS.md
├── README.md
└── renovate.json
```

## Install

You need a runner labelled self-hosted and homelab with buildah, skopeo, cosign, jq and trivy, access to its runner group, and the secrets ZOT_USER and ZOT_PASSWORD.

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

Pass the secrets explicitly, never with secrets: inherit.

## Usage

To turn on the trivy scans and fail the job on findings, add to the job:

```yaml
    with:
      raise-failure: true
      disable-trivy-fs: false
      disable-trivy-image: false
      images-for-scan: |
        zot.homelab/golden/runtime:go@sha256:<digest>
```

| Input | Default | Meaning |
| ----- | ------- | ------- |
| disable-gitleaks, disable-kics, disable-checkov | false | skip a tool |
| disable-trivy-fs, disable-trivy-image | true | false turns the scan on |
| images-for-scan | empty | up to 10 Zot images, each pinned by sha256 digest |
| raise-failure | false | fail the job on an error or gated findings |
| severity-threshold | HIGH | gate level for kics and trivy |
| repository, ref | caller repository | scan another public repository |

Each tool also has its own switch, such as kics-raise-failure. The other inputs are described in [the workflow file](.github/workflows/security-pipeline.yml).

The workflow returns verdict (pass or fail) and results, a JSON object with the status and counters of each tool. Reports are kept as an artifact for 7 days. More examples are in [examples](examples).

## Limitations

- checkov has no severity, so every failed check counts.
- trivy gates only vulnerabilities that have a fix.
- trivy image does not support images with Java archives, and does not verify image signatures.
- Scans are not isolated from the runner: connect only repositories you trust.
- A .trivyignore file in the repository hides findings silently, so put it under CODEOWNERS.
- Anyone signed in to GitHub can download the reports of a public repository. Secret values are removed, file names are not.

## License

[MIT](LICENSE)
