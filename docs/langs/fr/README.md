# PHP Package Skeleton

[![Source](https://img.shields.io/badge/source-GitHub-blue?style=flat-square)](https://github.com/yaleksandr89/php-package-skeleton)
[![CI](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4%20%7C%208.5%20%7C%208.6-777BB4?style=flat-square)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)](../../../LICENSE)

<!-- skeleton-cover:start -->
![PHP Package Skeleton — base de bibliothèque Composer](../../assets/php-package-skeleton-readme-cover.png)
<!-- skeleton-cover:end -->

## Choisissez une langue

| Русский | English | Español | 中文 | Français | Deutsch |
| --- | --- | --- | --- | --- | --- |
| [Русский](../../../README.md) | [English](../en/README.md) | [Español](../es/README.md) | [中文](../zh/README.md) | **Français** | [Deutsch](../de/README.md) |

<!-- skeleton-overview:start -->
Une base d’ingénierie pour les bibliothèques `Composer` indépendantes : `PSR-4`, exemple typé, `PHPUnit`, `PHPStan`, `PHP-CS-Fixer` et `GitHub Actions`. Le modèle lui-même n’est pas publié sur `Packagist`.
<!-- skeleton-overview:end -->

## Prérequis

- Consommateurs : `PHP 8.3–8.6`.
- Vérifications complètes : `PHP 8.5`, `Composer 2` et extensions de développement requises (`DOM`, `XML`, `XMLWriter`, `mbstring`, `tokenizer`, `ctype`, `filter` et `iconv`).
- La couverture locale nécessite `Xdebug` ou `PCOV`.

## Démarrage rapide

<!-- skeleton-clone:start -->
**Vous créez une bibliothèque ?** Suivez le [guide pas à pas](getting-started.md) : Local-first ou GitHub-first, prévisualisation, application, nettoyage et réglages GitHub. Les commandes suivantes vérifient uniquement le modèle.

Clonez le modèle pour vérifier son infrastructure ; ne le publiez pas comme paquet.

```bash
# Cloner le dépôt
git clone https://github.com/yaleksandr89/php-package-skeleton.git

# Entrer dans le répertoire du paquet
cd php-package-skeleton
```
<!-- skeleton-clone:end -->

```bash
# Installer les versions verrouillées
composer install

# Exécuter tous les contrôles de qualité
composer check
```

## API exemple

`Example::repeat()` répète une chaîne de 0 à 10 fois incluses. Une valeur hors intervalle déclenche `InvalidArgumentException`. Cet exemple est remplaçable et ne constitue pas l’API métier de la future bibliothèque.

```php
<?php

use Yaleksandr\PhpPackageSkeleton\Example;

require __DIR__ . '/vendor/autoload.php';

echo (new Example())->repeat('ab', 3);
```

## Documentation

- [Créer un paquet](getting-started.md)
- [Développement](development.md)
- [Contribuer](CONTRIBUTING.md)
- [Politique de sécurité](SECURITY.md)

## Retours

- [Anomalies](https://github.com/yaleksandr89/php-package-skeleton/issues)
- [Questions et idées](https://github.com/yaleksandr89/php-package-skeleton/discussions)
- [Signalement privé de vulnérabilité](https://github.com/yaleksandr89/php-package-skeleton/security/policy)

---

<p align="center">
  Si le projet vous a été utile, attribuez-lui une étoile sur GitHub pour aider les autres développeurs à le trouver. 🤘
</p>
