# Создание пакета

<!-- skeleton-only:start -->
Выберите один сценарий создания и один режим initializer. Остановитесь при любой ошибке; перед push проверьте remote. Если используете другую ветку, согласуйте имя в GitHub, Git и `--branch`: initializer не переименовывает Git-ветку.

## Local-first (предпочтительный сценарий)

Скачайте [ZIP ветки master](https://github.com/yaleksandr89/php-package-skeleton/archive/refs/heads/master.zip), распакуйте в новый каталог и назовите его `my-library`. Не используйте Fork: история нового пакета должна быть независимой. Из родительского каталога выполните команды ниже. Initializer работает и без `.git`, но подготовка индекса позволяет сразу просмотреть изменения. Не запускайте эти команды внутри исходного skeleton.

```bash
cd my-library && git init -b master && git add -- .
```

## GitHub-first

На [странице шаблона](https://github.com/yaleksandr89/php-package-skeleton/generate) выберите Use this template → Create a new repository, задайте владельца, имя `my-library`, видимость и оставьте Include all branches выключенным. Клонируйте именно новый репозиторий; рабочее дерево должно быть чистым, default branch — `master` в этом примере.

```bash
git clone -o github git@github.com:example-owner/my-library.git &&
cd my-library &&
git status &&
git branch --show-current
```

```bash
git switch -c chore/initialize-package
```

## Инициализация

Во всех примерах замените `example-owner` и `my-library` фактическими владельцем и именем нового репозитория; описание задайте на английском. Запускайте команды из корня новой копии, до установки зависимостей. Сначала справка и preview (без записи), затем отдельно применение. Composer name и namespace вычисляются автоматически; при необходимости задайте `--package`, `--namespace`, `--display`, `--branch`. Интерактивный режим без аргументов применяет план только после ответа `yes`. Не запускайте повторно после частичной ошибки записи: проверьте перечисленные изменённые файлы. Initializer не вызывает Git, Composer или сеть.

```bash
php tools/initialize.php --help
php tools/initialize.php \
  --owner=example-owner \
  --repo=my-library \
  --description="My independent PHP library."
```

```bash
php tools/initialize.php \
  --owner=example-owner \
  --repo=my-library \
  --description="My independent PHP library." \
  --apply
```

Выберите этот вариант только вместо preview/apply.

```bash
php tools/initialize.php
```

## После инициализации

После `Initialization applied.` просмотрите diff. Initializer уже заменил идентификаторы, убрал ссылки на старую обложку из README и удалил template-specific job из CI; сами четыре файла остаются. Удалите их только в производном пакете, не в исходном шаблоне. При смене владельца проверьте авторство, лицензионную атрибуцию и funding; не присваивайте чужие ссылки.

```bash
git diff --stat
git diff --check
git diff
```

```bash
git rm -- \
  tools/initialize.php \
  tools/test-initializer.php \
  tools/initialization-map.json \
  docs/assets/php-package-skeleton-readme-cover.png
```

На PHP 8.5 обновите lockfile и выполните полный gate. Предупреждение PHP-CS-Fixer о более новой версии PHP не отменяет проверку совместимости в CI. После успешных проверок просмотрите весь staged diff. Для реальной библиотеки замените Example и соответствующие тесты/consumer smoke, адаптируйте метаданные, шесть локалей, политику безопасности и обложки до публичного релиза.

```bash
php -v
composer update --prefer-dist && composer check && git diff --check
```

```bash
git add -u
git diff --cached --stat
git diff --cached --check
git diff --cached
```

## Первый commit и push

Local-first: создайте пустой репозиторий на GitHub без README, .gitignore и LICENSE, затем подключите проверенный remote и отправьте подписанный первый commit. GitHub-first: remote уже есть, отправьте ветку и создайте PR в master; после зелёного CI выполните merge и проверьте master. Не переписывайте историю начального коммита GitHub. Не публикуйте шаблон или временный smoke-пакет.

### Local-first

После создания пустого GitHub-репозитория настройте доступные General, Actions и Security до первого push; затем проверьте CI и rulesets.

```bash
git commit -S -m "feat: инициализировать PHP-пакет"
git remote add github git@github.com:example-owner/my-library.git
git remote -v
```

```bash
git push -u github master
```

### GitHub-first

```bash
git commit -S -m "feat: инициализировать PHP-пакет"
git remote -v
```

```bash
git push -u github chore/initialize-package
```
<!-- skeleton-only:end -->

## Настройки GitHub и первый CI

GitHub Template Repository копирует файлы, но не настройки, rulesets, Actions permissions, Advanced Security, topics, Social preview, secrets или variables. Настройте новый репозиторий самостоятельно по списку ниже; администрирование зависит от плана, visibility и прав. Не переносите секреты. Сначала настройте General, Actions и Security; rulesets для default branch добавляйте после первого зелёного CI (используйте реальные имена checks).

### General

| Настройка | Значение |
| --- | --- |
| Issues / Discussions | ON |
| Sponsorships | ON (при настроенном funding) |
| Preserve this repository / Enable release immutability | ON |
| Wikis / Projects | OFF |
| Allow merge commits / Automatically delete head branches | ON |
| Allow squash merging / Allow rebase merging / Allow auto-merge | OFF |
| Template repository | OFF (производный пакет); ON (только шаблон) |
| Topics / Social preview | По проекту |

### Actions → General

| Настройка | Значение |
| --- | --- |
| Allow OWNER, and select non-OWNER, actions and reusable workflows | ON |
| Allow actions created by GitHub / Allow actions by Marketplace verified creators | OFF |
| Require actions to be pinned to a full-length commit SHA | ON |
| Check, workflow run, status, artifact and log retention | 90 days |
| Require approval for all external contributors | ON |
| Read repository contents and packages permissions | ON |
| Allow GitHub Actions to create and approve pull requests | OFF |

Allow or block specified actions and reusable workflows (текущий CI):

```text
actions/checkout@*,
shivammathur/setup-php@*
```

### Rulesets

В Settings → Rulesets выберите New branch ruleset для default branch и New tag ruleset для `v*` (если используете релизные теги). В Actions выберите вариант с именем фактического владельца; приведённые значения относятся к текущему CI, а не произвольным новым actions.

| Настройка | Защита default branch | Protect release tags |
| --- | --- | --- |
| Enforcement status | Active | Active |
| Bypass list | Пустой | Пустой |
| Target | Default branch | `v*` |
| Restrict creations / updates | OFF / OFF | OFF / ON |
| Restrict deletions / Block force pushes | ON / ON | ON / ON |
| Require signed commits | ON | — |
| Require a pull request before merging | ON | — |
| Required approvals (один владелец) | 0 | — |
| Allowed merge methods | Merge | — |
| Require status checks to pass | Фактические успешные checks | — |
| Require branches to be up to date before merging | ON | — |
| Require extra approval for unattributed changes / linear history / merge queue / code owner review | OFF | — |

Для текущего CI добавьте следующие checks из успешного запуска GitHub Actions. У шаблона дополнительно требуются два `Template initialization`; у производного пакета их нет. Для тегов выберите Add target → Include by pattern → `v*`.

```text
ubuntu-latest / PHP 8.3 / Fresh dependencies
ubuntu-latest / PHP 8.4 / Fresh dependencies
ubuntu-latest / PHP 8.5 / Fresh dependencies
ubuntu-latest / PHP 8.6 / Fresh dependencies
windows-latest / PHP 8.3 / Fresh dependencies
windows-latest / PHP 8.4 / Fresh dependencies
windows-latest / PHP 8.5 / Fresh dependencies
windows-latest / PHP 8.6 / Fresh dependencies
Linux / PHP 8.5 / Locked dependencies
Linux / PHP 8.3 / Consumer install
```

### Advanced Security

| Настройка | Значение |
| --- | --- |
| Private vulnerability reporting / Dependency graph / Dependabot alerts | ON |
| Secret Protection / Push protection | ON |
| Automatic dependency submission | Disabled |
| Dependabot security updates / Grouped security updates / Malware alerts | OFF |
| AI Scan for repositories / AI Scan for pull requests / Scan for AI applications | OFF |
| Copilot Autofix / Agentic autofix | OFF |
| CodeQL analysis / Dependabot version updates | Не настроено |
| Check runs failure threshold | High or higher / Only errors |

После настройки Actions выполните ручной CI через Actions → CI → Run workflow; проверьте также PR и push в default branch. Ожидается 10 jobs у производной библиотеки (8 fresh, 1 locked, 1 consumer); у самого шаблона дополнительно 2 Template initialization. Не требуйте отсутствующих jobs. Теги и Releases нужны только по решению владельца; для реального релиза используйте подписанный annotated tag на проверенном SHA и immutable Release. Для временного smoke ничего не публикуйте.

[Разработка](development.md) · [README](../../../README.md)
