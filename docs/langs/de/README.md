# PHP Package Skeleton

[![Source](https://img.shields.io/badge/source-GitHub-blue?style=flat-square)](https://github.com/yaleksandr89/php-package-skeleton)
[![CI](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4%20%7C%208.5%20%7C%208.6-777BB4?style=flat-square)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)](../../../LICENSE)

<!-- skeleton-cover:start -->
![PHP Package Skeleton — Grundlage für Composer-Bibliotheken](../../assets/php-package-skeleton-readme-cover.png)
<!-- skeleton-cover:end -->

## Sprache auswählen

| Русский | English | Español | 中文 | Français | Deutsch |
| --- | --- | --- | --- | --- | --- |
| [Русский](../../../README.md) | [English](../en/README.md) | [Español](../es/README.md) | [中文](../zh/README.md) | [Français](../fr/README.md) | **Deutsch** |

<!-- skeleton-overview:start -->
Technische Grundlage für unabhängige `Composer`-Bibliotheken: `PSR-4`, typisiertes Beispiel, `PHPUnit`, `PHPStan`, `PHP-CS-Fixer` und `GitHub Actions`. Die Vorlage selbst wird nicht auf `Packagist` veröffentlicht.
<!-- skeleton-overview:end -->

## Voraussetzungen

- Verbraucher: `PHP 8.3–8.6`.
- Vollständige Prüfungen: `PHP 8.5`, `Composer 2` und benötigte Entwicklungs-Erweiterungen (`DOM`, `XML`, `XMLWriter`, `mbstring`, `tokenizer`, `ctype`, `filter` und `iconv`).
- Lokale Testabdeckung erfordert `Xdebug` oder `PCOV`.

## Schnellstart

<!-- skeleton-clone:start -->
**Neue Bibliothek erstellen?** Folgen Sie der [Schritt-für-Schritt-Anleitung](getting-started.md): Local-first oder GitHub-first, Vorschau, Anwenden, Bereinigung und GitHub-Einstellungen. Die folgenden Befehle prüfen nur die Vorlage selbst.

Klonen Sie die Vorlage, um ihre Infrastruktur zu prüfen; veröffentlichen Sie sie nicht als Paket.

```bash
# Repository klonen
git clone https://github.com/yaleksandr89/php-package-skeleton.git

# Ins Paketverzeichnis wechseln
cd php-package-skeleton
```
<!-- skeleton-clone:end -->

```bash
# Fixierte Versionen installieren
composer install

# Alle Qualitätsprüfungen ausführen
composer check
```

## Beispiel-API

`Example::repeat()` wiederholt einen String 0 bis 10 Mal einschließlich. Werte außerhalb des Bereichs lösen `InvalidArgumentException` aus. Dies ist ein austauschbares Beispiel, keine fachliche API der künftigen Bibliothek.

```php
<?php

use Yaleksandr\PhpPackageSkeleton\Example;

require __DIR__ . '/vendor/autoload.php';

echo (new Example())->repeat('ab', 3);
```

## Dokumentation

- [Paket erstellen](getting-started.md)
- [Entwicklung](development.md)
- [Mitwirken](CONTRIBUTING.md)
- [Sicherheitsrichtlinie](SECURITY.md)

## Rückmeldungen

- [Fehler](https://github.com/yaleksandr89/php-package-skeleton/issues)
- [Fragen und Ideen](https://github.com/yaleksandr89/php-package-skeleton/discussions)
- [Private Meldung von Schwachstellen](https://github.com/yaleksandr89/php-package-skeleton/security/policy)

---

<p align="center">
  Wenn das Projekt hilfreich war, geben Sie ihm einen Stern auf GitHub, damit andere Entwickler es leichter finden. 🤘
</p>
