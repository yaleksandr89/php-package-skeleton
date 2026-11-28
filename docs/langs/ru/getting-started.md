# Создание пакета

<!-- skeleton-only:start -->
## Local-first (предпочтительный сценарий)

Скачайте ZIP default branch с GitHub, распакуйте в новый пустой каталог. Не используйте Fork: будущий пакет должен иметь независимую историю. Запустите initializer до разработки и до установки зависимостей.

## GitHub-first

На странице шаблона выберите Use this template → Create a new repository, затем клонируйте новый репозиторий. Убедитесь, что checkout чистый; запустите initializer до установки зависимостей. Имена и история нового репозитория не зависят от истории шаблона.

## Инициализация

Initializer запрашивает GitHub owner, имя репозитория, Composer name, namespace, отображаемое имя, английское описание и default branch. По умолчанию показывает план; запись выполняется только после явного подтверждения. Не вызывает Git, Composer или сеть. Запускайте в чистой копии; при ошибке записи проверьте перечисленные изменённые файлы, не запускайте повторно поверх частичного результата.

```bash
php tools/initialize.php
```

## После инициализации

Проверьте diff. Уберите одноразовый initializer, его тесты и CI-проверку шаблона, старую обложку и оставшиеся указания по созданию пакета в рамках согласованного Git batch. На PHP 8.5 обновите lockfile и выполните проверки. Замените пример фактическим API, адаптируйте metadata, шесть локалей, политику безопасности и обложки перед публичным релизом.

При изменении владельца проверьте авторство, лицензионную атрибуцию и funding. Ссылки исходного владельца нельзя автоматически присваивать другому владельцу.
<!-- skeleton-only:end -->

```bash
composer update --prefer-dist
composer check
```

## GitHub и первый CI

<!-- skeleton-only:start -->
Для local-first владелец инициализирует Git с веткой master (или согласованной веткой), создаёт signed commit и пустой GitHub repository без README/лицензии, затем добавляет подтверждённый remote и выполняет push. Для GitHub-first используйте собственный checkout нового repo. Настройки не наследуются автоматически: включите Issues, Discussions, Private vulnerability reporting, dependency graph и push protection по доступности; настройте Actions read-only, разрешите только фактически используемые SHA-pinned actions. После первого зелёного push добавьте защиту default branch: Require signed commits, Require a pull request before merging, Require status checks to pass, Require branches to be up to date before merging; approvals 0 для одного владельца. Проверьте PR и manual CI. Template repository включается только для самого шаблона. Social preview устанавливается отдельно. Не публикуйте шаблон или временный smoke-пакет.
<!-- skeleton-only:end -->

[Разработка](development.md) · [README](../../../README.md)
