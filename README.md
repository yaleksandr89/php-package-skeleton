# PHP Package Skeleton

[![Source](https://img.shields.io/badge/source-GitHub-blue?style=flat-square)](https://github.com/yaleksandr89/php-package-skeleton)
[![CI](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4%20%7C%208.5%20%7C%208.6-777BB4?style=flat-square)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)](LICENSE)

<!-- skeleton-cover:start -->
![PHP Package Skeleton — основа Composer-библиотеки](docs/assets/php-package-skeleton-readme-cover.png)
<!-- skeleton-cover:end -->

## Выберите язык

| Русский | English | Español | 中文 | Français | Deutsch |
| --- | --- | --- | --- | --- | --- |
| **Русский** | [English](docs/langs/en/README.md) | [Español](docs/langs/es/README.md) | [中文](docs/langs/zh/README.md) | [Français](docs/langs/fr/README.md) | [Deutsch](docs/langs/de/README.md) |

<!-- skeleton-overview:start -->
Готовая инженерная основа для независимых `Composer`-библиотек: `PSR-4`, типизированный пример, `PHPUnit`, `PHPStan`, `PHP-CS-Fixer` и `GitHub Actions`. Сам шаблон не публикуется в `Packagist`.
<!-- skeleton-overview:end -->

## Требования

- Для потребителя: `PHP 8.3–8.6`.
- Для полного набора проверок: `PHP 8.5`, `Composer 2` и необходимые расширения dev-инструментов (`DOM`, `XML`, `XMLWriter`, `mbstring`, `tokenizer`, `ctype`, `filter` и `iconv`).
- Для локального покрытия нужен `Xdebug` или `PCOV`.

## Быстрый старт

<!-- skeleton-clone:start -->
**Создаёте новую библиотеку?** Перейдите к [пошаговой инструкции](docs/langs/ru/getting-started.md): Local-first или GitHub-first, preview, применение, очистка и настройки GitHub. Команды ниже предназначены только для проверки самого шаблона.

Клонируйте шаблон, чтобы проверить его инфраструктуру; не публикуйте его как пакет.

```bash
# Скачать репозиторий
git clone https://github.com/yaleksandr89/php-package-skeleton.git

# Перейти в каталог пакета
cd php-package-skeleton
```
<!-- skeleton-clone:end -->

```bash
# Установить версии из lockfile
composer install

# Выполнить полный набор проверок
composer check
```

## Демонстрационный API

`Example::repeat()` повторяет строку от 0 до 10 раз включительно. При числе вне диапазона выбрасывает `InvalidArgumentException`. Это заменяемый пример, а не предметный API будущей библиотеки.

```php
<?php

use Yaleksandr\PhpPackageSkeleton\Example;

require __DIR__ . '/vendor/autoload.php';

echo (new Example())->repeat('ab', 3);
```

## Документация

- [Создание пакета](docs/langs/ru/getting-started.md)
- [Разработка](docs/langs/ru/development.md)
- [Участие в разработке](.github/CONTRIBUTING.md)
- [Политика безопасности](.github/SECURITY.md)

## Обратная связь

- [Ошибки](https://github.com/yaleksandr89/php-package-skeleton/issues)
- [Вопросы и идеи](https://github.com/yaleksandr89/php-package-skeleton/discussions)
- [Приватное сообщение об уязвимости](https://github.com/yaleksandr89/php-package-skeleton/security/policy)

---

<p align="center">
  Если проект оказался полезен, поставьте звезду на GitHub — так его будет проще найти другим разработчикам. 🤘
</p>
