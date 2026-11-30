# PHP Package Skeleton

[![Source](https://img.shields.io/badge/source-GitHub-blue?style=flat-square)](https://github.com/yaleksandr89/php-package-skeleton)
[![CI](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4%20%7C%208.5%20%7C%208.6-777BB4?style=flat-square)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)](../../../LICENSE)

<!-- skeleton-cover:start -->
![PHP Package Skeleton — Composer 库基础](../../assets/php-package-skeleton-readme-cover.png)
<!-- skeleton-cover:end -->

## 选择语言

| Русский | English | Español | 中文 | Français | Deutsch |
| --- | --- | --- | --- | --- | --- |
| [Русский](../../../README.md) | [English](../en/README.md) | [Español](../es/README.md) | **中文** | [Français](../fr/README.md) | [Deutsch](../de/README.md) |

<!-- skeleton-overview:start -->
独立 `Composer` 库的工程基础：`PSR-4`、类型化示例、`PHPUnit`、`PHPStan`、`PHP-CS-Fixer` 和 `GitHub Actions`。模板本身不发布到 `Packagist`。
<!-- skeleton-overview:end -->

## 要求

- 使用者：`PHP 8.3–8.6`。
- 完整检查：`PHP 8.5`、`Composer 2` 及开发工具所需扩展（`DOM`、`XML`、`XMLWriter`、`mbstring`、`tokenizer`、`ctype`、`filter`、`iconv`）。
- 本地覆盖率需要 `Xdebug` 或 `PCOV`。

## 快速开始

<!-- skeleton-clone:start -->
**创建新库？** 请阅读[分步指南](getting-started.md)：Local-first 或 GitHub-first、预览、应用、清理及 GitHub 设置。下面的命令仅用于检查模板本身。

克隆模板以检查工程设施；不要将模板作为包发布。

```bash
# 克隆仓库
git clone https://github.com/yaleksandr89/php-package-skeleton.git

# 进入软件包目录
cd php-package-skeleton
```
<!-- skeleton-clone:end -->

```bash
# 安装锁定的版本
composer install

# 运行全部质量检查
composer check
```

## 示例 API

`Example::repeat()` 将字符串重复 0 到 10 次（含端点）。超出范围会抛出 `InvalidArgumentException`。这是可替换的示例，而不是未来库的业务 API。

```php
<?php

use Yaleksandr\PhpPackageSkeleton\Example;

require __DIR__ . '/vendor/autoload.php';

echo (new Example())->repeat('ab', 3);
```

## 文档

- [创建软件包](getting-started.md)
- [开发](development.md)
- [参与贡献](CONTRIBUTING.md)
- [安全策略](SECURITY.md)

## 反馈

- [问题](https://github.com/yaleksandr89/php-package-skeleton/issues)
- [提问与建议](https://github.com/yaleksandr89/php-package-skeleton/discussions)
- [私下报告漏洞](https://github.com/yaleksandr89/php-package-skeleton/security/policy)

---

<p align="center">
  如果这个项目对您有帮助，请在 GitHub 上点亮星标，方便其他开发者找到它。🤘
</p>
