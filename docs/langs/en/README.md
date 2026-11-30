# PHP Package Skeleton

[![Source](https://img.shields.io/badge/source-GitHub-blue?style=flat-square)](https://github.com/yaleksandr89/php-package-skeleton)
[![CI](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4%20%7C%208.5%20%7C%208.6-777BB4?style=flat-square)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)](../../../LICENSE)

<!-- skeleton-cover:start -->
![PHP Package Skeleton — Composer library foundation](../../assets/php-package-skeleton-readme-cover.png)
<!-- skeleton-cover:end -->

## Choose a language

| Русский | English | Español | 中文 | Français | Deutsch |
| --- | --- | --- | --- | --- | --- |
| [Русский](../../../README.md) | **English** | [Español](../es/README.md) | [中文](../zh/README.md) | [Français](../fr/README.md) | [Deutsch](../de/README.md) |

<!-- skeleton-overview:start -->
An engineering foundation for independent `Composer` libraries: `PSR-4`, a typed example, `PHPUnit`, `PHPStan`, `PHP-CS-Fixer` and `GitHub Actions`. The template itself is not published on `Packagist`.
<!-- skeleton-overview:end -->

## Requirements

- Consumers: `PHP 8.3–8.6`.
- Full checks: `PHP 8.5`, `Composer 2` and required development extensions (`DOM`, `XML`, `XMLWriter`, `mbstring`, `tokenizer`, `ctype`, `filter` and `iconv`).
- Local coverage requires `Xdebug` or `PCOV`.

## Quick start

<!-- skeleton-clone:start -->
**Creating a new library?** Follow the [step-by-step guide](getting-started.md): Local-first or GitHub-first, preview, apply, cleanup and GitHub settings. The commands below are only for checking the template itself.

Clone the template to check its infrastructure; do not publish it as a package.

```bash
# Clone the repository
git clone https://github.com/yaleksandr89/php-package-skeleton.git

# Enter the package directory
cd php-package-skeleton
```
<!-- skeleton-clone:end -->

```bash
# Install the locked versions
composer install

# Run all quality checks
composer check
```

## Example API

`Example::repeat()` repeats a string 0 to 10 times inclusive. Counts outside this range throw `InvalidArgumentException`. This is a replaceable example, not the future library’s domain API.

```php
<?php

use Yaleksandr\PhpPackageSkeleton\Example;

require __DIR__ . '/vendor/autoload.php';

echo (new Example())->repeat('ab', 3);
```

## Documentation

- [Creating a package](getting-started.md)
- [Development](development.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Feedback

- [Issues](https://github.com/yaleksandr89/php-package-skeleton/issues)
- [Questions and ideas](https://github.com/yaleksandr89/php-package-skeleton/discussions)
- [Private vulnerability reporting](https://github.com/yaleksandr89/php-package-skeleton/security/policy)

---

<p align="center">
  If the project was useful, star it on GitHub so other developers can find it more easily. 🤘
</p>
