# security-pipeline

[English version](README.md)

Reusable workflow для GitHub Actions: ищет в репозитории секреты, ошибки IaC и уязвимости. Работает на self-hosted раннере без Docker.

## Быстрый старт

Нужны раннер с метками self-hosted и homelab и секреты `ZOT_USER`, `ZOT_PASSWORD`. Добавьте `.github/workflows/security.yml`:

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

## Возможности

- **Секреты и IaC:** gitleaks, kics и checkov включены по умолчанию.
- **Уязвимости:** trivy проверяет зависимости и образы, если его включить.
- **Мягкий старт:** находки не роняют job, пока вы этого не попросите.

## Использование

Чтобы находки роняли job и проверялись зависимости, добавьте в job:

```yaml
    with:
      raise-failure: true
      disable-trivy-fs: false
```

Все входы — в [workflow](.github/workflows/security-pipeline.yml), другие варианты — в [примерах](examples).

**Подключайте только доверенные репозитории:** сканы не изолированы от раннера.

## Структура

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

## Лицензия

[MIT](LICENSE)
