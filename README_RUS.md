# security-pipeline

🇬🇧 [English version](README.md)

Reusable workflow GitHub Actions, который проверяет репозиторий на секреты, ошибки конфигурации IaC и уязвимые зависимости, а список образов из Zot на уязвимости, через gitleaks, kics, checkov и trivy.

Сканеры запускаются из подписанных образов в Zot, на раннере `["self-hosted","homelab"]`, без docker. По умолчанию они только сообщают о находках: job остаётся зелёным, пока ты сам не попросишь его падать.

## Что запускается

| Инструмент    | Что ищет                                          | Что считает гейт                                      |
| ------------- | ------------------------------------------------- | ----------------------------------------------------- |
| `gitleaks`    | секреты в рабочем дереве (не в истории)           | каждую находку                                        |
| `kics`        | ошибки конфигурации IaC                           | находки не ниже `severity-threshold`                  |
| `checkov`     | ошибки конфигурации IaC                           | каждую проваленную проверку                           |
| `trivy fs`    | уязвимые зависимости в lockfile (SCA)             | находки с исправлением не ниже `severity-threshold`   |
| `trivy image` | уязвимые пакеты в перечисленных образах из Zot    | находки с исправлением не ниже `severity-threshold`   |

Секреты ищет только gitleaks: у kics и checkov поиск секретов выключен. `trivy fs` и `trivy image` выключены по умолчанию: в репозитории с lockfile поставь `disable-trivy-fs: false`, а чтобы проверять образы, поставь `disable-trivy-image: false` и заполни `images-for-scan`.

## Быстрый старт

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

Репозиторию нужен доступ к runner group и секреты `ZOT_USER` и `ZOT_PASSWORD`. Передавай их явно, не через `secrets: inherit`. Чтобы запускать только вручную, оставь `workflow_dispatch` единственным триггером.

## Входы

| Вход                                                     | По умолчанию                 | Смысл                                                            |
| -------------------------------------------------------- | ---------------------------- | ---------------------------------------------------------------- |
| `runner`                                                 | `["self-hosted","homelab"]`  | JSON-массив меток `runs-on`                                      |
| `timeout-minutes`                                        | `30`                         | таймаут job                                                      |
| `repository`, `ref`                                      | вызывающий репозиторий       | проверить другой публичный репозиторий                           |
| `artifact-name`                                          | `security-pipeline-reports`  | имя артефакта с отчётами                                         |
| `severity-threshold`                                     | `HIGH`                       | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` или `INFO`; kics, trivy fs и trivy image |
| `disable-gitleaks`, `disable-kics`, `disable-checkov`    | `false`                      | пропустить инструмент                                            |
| `disable-trivy-fs`                                       | `true`                       | `false` включает trivy fs                                        |
| `disable-trivy-image`                                    | `true`                       | `false` включает trivy image                                     |
| `images-for-scan`                                        | пусто                        | образы для trivy image, правила ниже                             |
| `raise-failure`                                          | `false`                      | уронить job, если инструмент в `error` или есть находки гейта    |
| `gitleaks-raise-failure`, `kics-raise-failure`, `checkov-raise-failure`, `trivy-fs-raise-failure`, `trivy-image-raise-failure` | `false` | то же для одного инструмента           |
| `image-gitleaks`, `image-kics`, `image-checkov`, `image-trivy` | пин                    | пин образа, см. [Пины образов](#пины-образов)                    |

Секреты `zot-user` и `zot-password` обязательны: пользователь Zot, который читает `golden/**`, `mirror/**` и репозитории Zot из `images-for-scan`.

Выходы: `results` (JSON по инструментам, ключи `gitleaks`, `kics`, `checkov`, `trivy_fs`, `trivy_image`: `status` `ok`, `error` или `skipped`, `findings`, `gated`, `incomplete`, `raise`) и `verdict` (`pass` или `fail`). В следующем job читаются через `fromJSON(needs.<job>.outputs.results)`. `trivy_image` — одна запись на весь список: разбивка по образам есть только в артефакте и в логе.

Чтобы проверять образы, добавь в job выше:

```yaml
    with:
      disable-trivy-image: false
      images-for-scan: |
        zot.homelab/golden/runtime:go@sha256:<digest>
        zot.homelab/cache/app:1.4.0@sha256:<digest>
```

Правила для `images-for-scan`:

- Элементы имеют вид `zot.homelab/<path>[:<tag>]@sha256:<digest>` и разделены пробелами или переводами строки. Другие реестры отвергаются. Тег служит только пометкой: образ тянется по `<path>@<digest>`.
- Не больше 10 образов (повтор считается один раз), 2 GiB в сжатом виде на образ и 8 GiB суммарно. Из мультиплатформенного index берётся образ `linux/amd64`. Архитектура одиночного манифеста не проверяется, поэтому образ другой архитектуры сканируется как есть.
- Пустой список, неверный элемент или больше 10 образов дают `trivy_image` в `error`, а не пропуск, и job остаётся зелёным, пока не включён переключатель raise. При `disable-trivy-image: true` список игнорируется, об этом предупреждает warning.
- Образ с проблемой (`fetch failed`, `not a container image` — например Helm-чарт или подпись, `no linux/amd64 image`, `too large`, `size mismatch`, `scan failed`, `timeout`, `java db required`, `invalid report`, `not an image artifact`, `skopeo missing`) тоже переводит `trivy_image` в `error`, но остальные образы списка всё равно сканируются и учитываются. Причина по каждому образу есть в артефакте и в логе.
- Образ может скачиваться до 5 минут и сканироваться до 6: для длинных списков подними `timeout-minutes`.
- Список тяжёлых образов выноси в отдельный вызов с выключенными остальными инструментами: в пробном прогоне пик пода дошёл до 5,79 GB при лимите памяти 6Gi.

## Как работает гейт

- Инструмент `ok`, если сканер завершился с кодом 0 и отчёт валиден. Всё остальное — `error`, а не «0 находок».
- Job падает, только если включён `raise-failure` (или переключатель этого инструмента) и у инструмента `error` или есть находки гейта.
- Сломанный пин, упавший `cosign verify`, pull или logout роняют job всегда.
- У checkov OSS нет severity, поэтому считается каждая проваленная проверка. Блокирующий режим начинай с `kics-raise-failure: true`.
- `incomplete` — сколько частей скана сканер не смог прочитать. Это только предупреждение.
- `raise-failure` включает `trivy_fs` и `trivy_image`, только когда они включены. Без lockfile `trivy_fs` даёт `ok` с 0 находок и предупреждением: `ok` не значит «чисто».
- `trivy_image` даёт `ok`, только если прошла его canary-проверка (встроенный образ Debian с устаревшим пакетом должен дать находку), список верен и все образы просканированы. `incomplete` считает образы с неизвестной или снятой с поддержки ОС.
- trivy относит находку к гейту, только если у неё есть исправление: без исправления она попадает в `findings` и в отчёт, но не в `gated`.
- Возраст Trivy DB в целых часах: больше 72 — предупреждение, больше 168 — `status: error` без перехода на публичный реестр, DB с датой больше чем на 1 час в будущем тоже даёт `status: error`. `trivy fs` и `trivy image` используют одну DB на job.

## Отчёты

Артефакт хранится 7 дней и содержит `gitleaks.json`, `kics/kics.json`, `checkov.json`, `trivy_fs.json` и `trivy_image.json` (`Images`: по каждому образу `Ref`, `Status`, `Reason`, ОС и уязвимости). Отчёты собираются заново из списка разрешённых полей, поэтому значения секретов и исходный текст отбрасываются, а `ENV`, история и labels образа в отчёт не попадают. Имена файлов и ресурсов остаются видны, а артефакт публичного репозитория может скачать любой залогиненный пользователь GitHub.

## Безопасность

- Workflow запускается только на `push`, `pull_request`, `workflow_dispatch`, `schedule` и `merge_group`, на любом другом событии он падает. Форк-PR не получают секреты, поэтому закрывай job условием, как в примере.
- Креды Zot живут только пока тянутся образы (сканеров и из `images-for-scan`) и хост-`trivy` качает DB, и удаляются до сканов. Список принимает только Zot, поэтому креды больше никуда не уходят.
- Что монтируется в контейнер сканера: `gitleaks`, `kics`, `checkov` и `trivy fs` получают workspace на чтение и свою выходную папку на запись, `trivy fs` ещё DB и папку canary на чтение. `trivy image` workspace не получает: каждый образ и canary сканируются в новом контейнере, где каталог образа, DB и конфиг trivy с ignore-файлом доступны на чтение, а выходная папка и `/tmp` этого образа на запись. Других ограничений у контейнера нет, см. Ограничения.
- `.checkov.yaml` и `kics.config` проверяемого репозитория игнорируются: они могут запустить код или подменить запросы. `.gitleaks.toml` учитывается.
- Inline-подавления (`#checkov:skip`, `# kics-scan ignore-line`, `gitleaks:allow`) работают, поэтому проверяй их как код.
- `trivy fs` сканирует офлайн: DB (около 1,8 GB в распакованном виде) качает `trivy` на хосте раннера, он должен быть там установлен, до logout из зеркала в Zot, а из публичного реестра только если скачивание из зеркала не удалось или его DB непригодна. Подпись DB не проверяется. `trivy.yaml` проверяемого репозитория игнорируется, его `.trivyignore` учитывается и молча скрывает находки, поэтому закрой его CODEOWNERS.
- Скан чужого репозитория через `repository` — по мере сил: сканеры всё равно разбирают его файлы.
- Образы из `images-for-scan` не запускаются и не распаковываются на хосте. Они сохраняются как сжатые каталоги OCI до logout, а `trivy image` читает их с диска, DB берёт с хоста. Список не выводится из сканируемых файлов. В прогоне `pull_request` из того же репозитория и список, и `.trivyignore` задаёт сам pull request.
- `.trivyignore` вызывающего репозитория применяется к сканам образов и молча скрывает находки, поэтому закрой его CODEOWNERS. При заданном `repository` он не применяется.

## Пины образов

Значения по умолчанию — `zot.homelab/golden/<tool>:<дата>-<sha>@sha256:<digest>` в `.github/workflows/security-pipeline.yml`. Каждый пин проверяется регулярным выражением и подписью `common/image/cosign.pub` до pull. Renovate не видит Zot, поэтому обновляй вручную: `skopeo inspect` для digest, `cosign verify --key common/image/cosign.pub --insecure-ignore-tlog=true <repo>@<digest>`, затем pull request.

## Ограничения

- gitleaks сканирует только рабочее дерево. Для истории есть [`ci-templates/security.yml`](https://github.com/as-platform/ci-templates); в репозитории вызывай один из двух workflow, не оба.
- Сетевой изоляции нет, офлайн держится только на флагах сканеров: `trivy fs` и `trivy image` запускаются с `--offline-scan` и `--skip-db-update` и читают DB с диска; `trivy image` читает с диска и образ. `--network none` передаётся, но на раннере он не создаёт отдельный сетевой namespace: контейнер всё равно видит сеть пода и `eth0`, поэтому скан офлайн держат только флаги, и это не проверяется в рантайме.
- Контейнер скана делит PID namespace с job раннера: он видит процесс шага и его родителя и может прочитать окружение родителя. Запись через `/proc/<pid>/root` до хоста не доходит, `$RUNNER_TEMP` не смонтирован. Контейнер работает как непривилегированный пользователь раннера, root только внутри его user namespace. Все сканеры используют одну схему `buildah run`.
- `trivy fs` не читает JAR, WAR и EAR и читает `pom.xml` без parent и BOM, поэтому такие части попадают в `incomplete`.
- `trivy image` не поддерживает Java: образ с JAR роняет скан, поэтому такой образ получает `error` с причиной `java db required`.
- Подписи образов из `images-for-scan` не проверяются. Подделанный образ может скрыть свои пакеты: `ok` при 0 распознанных пакетов даёт предупреждение и не доказывает, что образ чистый.
- `trivy image` берёт образы только из Zot, не больше 10 за вызов, и рассчитан на `linux/amd64`.
- `image-build.yml` в `golden-images` ставит гейт при сборке с `.trivyignore` и `--ignore-unfixed`. `trivy image` повторно сканирует закреплённый образ по свежей DB, поэтому у golden-образа возможен `gated > 0` после зелёной сборки.
- `ci-templates/security.yml` тоже запускает `trivy fs` (уязвимости, секреты, конфигурации): вызывай один из двух workflow, не оба.
- Через `repository` проверяются только публичные репозитории. Подкаталог монорепо отдельно не проверить.
- Пользователь Zot умеет и писать в Zot: подключай только репозитории, которым доверяешь.

## Примеры

- `examples/lvl_2_base.yml`: мягкий режим на push, pull request и ручной запуск
- `examples/lvl_5_blocking.yml`: `raise-failure: true` и deploy-job, который ждёт гейта
- `examples/scan_external_repo.yml`: ручной скан другого публичного репозитория

## Связанные репозитории

- [`ci-templates`](https://github.com/as-platform/ci-templates): `zot-login` и сервисные workflow
- [`golden-images`](https://github.com/as-platform/golden-images): собирает и подписывает образы сканеров
- [`runner-smoke`](https://github.com/as-platform/runner-smoke): сквозные проверки этого pipeline
- [`k3s`](https://github.com/as-platform/k3s): GitOps-репозиторий с раннером и Zot

## Лицензия

MIT, см. [`LICENSE`](LICENSE).
