# PHP Package Skeleton

[![Source](https://img.shields.io/badge/source-GitHub-blue?style=flat-square)](https://github.com/yaleksandr89/php-package-skeleton)
[![CI](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/yaleksandr89/php-package-skeleton/actions/workflows/ci.yml)
[![PHP](https://img.shields.io/badge/PHP-8.3%20%7C%208.4%20%7C%208.5%20%7C%208.6-777BB4?style=flat-square)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square)](../../../LICENSE)

<!-- skeleton-cover:start -->
![PHP Package Skeleton — base para bibliotecas Composer](../../assets/php-package-skeleton-readme-cover.png)
<!-- skeleton-cover:end -->

## Elija un idioma

| Русский | English | Español | 中文 | Français | Deutsch |
| --- | --- | --- | --- | --- | --- |
| [Русский](../../../README.md) | [English](../en/README.md) | **Español** | [中文](../zh/README.md) | [Français](../fr/README.md) | [Deutsch](../de/README.md) |

<!-- skeleton-overview:start -->
Base de ingeniería para bibliotecas `Composer` independientes: `PSR-4`, un ejemplo tipado, `PHPUnit`, `PHPStan`, `PHP-CS-Fixer` y `GitHub Actions`. La plantilla no se publica en `Packagist`.
<!-- skeleton-overview:end -->

## Requisitos

- Consumidores: `PHP 8.3–8.6`.
- Comprobaciones completas: `PHP 8.5`, `Composer 2` y extensiones de desarrollo necesarias (`DOM`, `XML`, `XMLWriter`, `mbstring`, `tokenizer`, `ctype`, `filter` e `iconv`).
- La cobertura local requiere `Xdebug` o `PCOV`.

## Inicio rápido

<!-- skeleton-clone:start -->
**¿Va a crear una biblioteca?** Siga la [guía paso a paso](getting-started.md): Local-first o GitHub-first, vista previa, aplicación, limpieza y configuración de GitHub. Los comandos siguientes solo comprueban la plantilla.

Clone la plantilla para comprobar su infraestructura; no la publique como paquete.

```bash
# Clonar el repositorio
git clone https://github.com/yaleksandr89/php-package-skeleton.git

# Entrar en el directorio del paquete
cd php-package-skeleton
```
<!-- skeleton-clone:end -->

```bash
# Instalar las versiones fijadas
composer install

# Ejecutar todos los controles de calidad
composer check
```

## API de ejemplo

`Example::repeat()` repite una cadena entre 0 y 10 veces inclusive. Fuera del intervalo lanza `InvalidArgumentException`. Es un ejemplo reemplazable, no la API de dominio de la futura biblioteca.

```php
<?php

use Yaleksandr\PhpPackageSkeleton\Example;

require __DIR__ . '/vendor/autoload.php';

echo (new Example())->repeat('ab', 3);
```

## Documentación

- [Crear un paquete](getting-started.md)
- [Desarrollo](development.md)
- [Contribuir](CONTRIBUTING.md)
- [Política de seguridad](SECURITY.md)

## Comentarios

- [Incidencias](https://github.com/yaleksandr89/php-package-skeleton/issues)
- [Preguntas e ideas](https://github.com/yaleksandr89/php-package-skeleton/discussions)
- [Notificación privada de vulnerabilidades](https://github.com/yaleksandr89/php-package-skeleton/security/policy)

---

<p align="center">
  Si el proyecto le resultó útil, dele una estrella en GitHub para que otros desarrolladores lo encuentren más fácilmente. 🤘
</p>
