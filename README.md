# security-pipeline

[Русская версия](README_RUS.md)

Reusable GitHub Actions workflow that finds secrets, IaC misconfigurations and vulnerabilities in your repository. It runs on a self-hosted runner without Docker.

## Quickstart

You need a runner labelled self-hosted and homelab and the secrets `ZOT_USER`, `ZOT_PASSWORD`. Add `.github/workflows/security.yml`:

```yaml
name: security
on:
  push: { branches: [main] }
  pull_request:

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

## Features

- **Secrets and IaC:** gitleaks, kics and checkov run by default.
- **Vulnerabilities:** trivy scans dependencies and images when you turn it on.
- **Soft start:** findings do not fail the job until you ask.

## Usage

To fail the job on findings and scan dependencies, add to the job:

```yaml
    with:
      raise-failure: true
      disable-trivy-fs: false
```

See all inputs in [the workflow](.github/workflows/security-pipeline.yml) and more [examples](examples).

**Connect only repositories you trust:** scans are not isolated from the runner.

## Structure

```text
.
├── .github
│   └── workflows
├── common
│   ├── fetch_images
│   ├── image
│   ├── logout
│   ├── prepare
│   ├── quality_gate
│   └── trivy_db
├── examples
└── tools
    ├── SAST
    │   ├── IAC
    │   └── SECRETS
    ├── SCA
    │   └── trivy_fs
    └── SCA_CONTAINERS
        └── trivy_image
```

## License

[MIT](LICENSE)
