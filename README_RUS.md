# security-pipeline

🇬🇧 [English version](README.md)

Reusable workflow для GitHub Actions: ищет в репозитории секреты, ошибки конфигурации IaC и уязвимые зависимости, а в образах контейнеров — уязвимости. Работает на self-hosted раннере без docker.

| Инструмент  | Что находит                                  | По умолчанию |
| ----------- | -------------------------------------------- | ------------ |
| gitleaks    | секреты в рабочем дереве, не в истории       | включён      |
| kics        | ошибки конфигурации IaC                      | включён      |
| checkov     | ошибки конфигурации IaC                      | включён      |
| trivy fs    | уязвимые зависимости в lockfile              | выключен     |
| trivy image | уязвимые пакеты в перечисленных образах Zot  | выключен     |

По умолчанию инструменты только пишут отчёт: job остаётся зелёным, пока вы не включите падение. Ошибки подготовки — неверная подпись образа, неудачный вход в Zot, неподдерживаемое событие — роняют его всегда.

## Структура репозитория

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

## Установка

Нужны раннер с метками self-hosted и homelab, на котором есть buildah, skopeo, cosign, jq и trivy, доступ к его runner group и секреты ZOT_USER и ZOT_PASSWORD.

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

Передавайте секреты явно, не через secrets: inherit.

## Использование

Чтобы включить сканы trivy и ронять job при находках, добавьте в job:

```yaml
    with:
      raise-failure: true
      disable-trivy-fs: false
      disable-trivy-image: false
      images-for-scan: |
        zot.homelab/golden/runtime:go@sha256:<digest>
```

| Вход | По умолчанию | Назначение |
| ---- | ------------ | ---------- |
| disable-gitleaks, disable-kics, disable-checkov | false | пропустить инструмент |
| disable-trivy-fs, disable-trivy-image | true | false включает скан |
| images-for-scan | пусто | до 10 образов Zot, каждый с digest sha256 |
| raise-failure | false | ронять job при ошибке или находках, которые учитывает гейт |
| severity-threshold | HIGH | порог для kics и trivy |
| repository, ref | репозиторий вызывающего | сканировать другой публичный репозиторий |

У каждого инструмента есть и свой переключатель, например kics-raise-failure. Остальные входы описаны в [файле workflow](.github/workflows/security-pipeline.yml).

Workflow возвращает verdict (pass или fail) и results — JSON со статусом и счётчиками каждого инструмента. Отчёты хранятся в артефакте 7 дней. Другие примеры — в [examples](examples).

## Ограничения

- У checkov нет severity, поэтому считается каждая проваленная проверка.
- trivy учитывает в пороге только уязвимости, у которых есть исправление.
- trivy image не поддерживает образы с Java-архивами и не проверяет подписи образов.
- Сканы не изолированы от раннера: подключайте только репозитории, которым доверяете.
- Файл .trivyignore в репозитории молча скрывает находки, поэтому закройте его через CODEOWNERS.
- Отчёты публичного репозитория может скачать любой вошедший в GitHub. Значения секретов вырезаны, имена файлов остаются.

## Лицензия

[MIT](LICENSE)
