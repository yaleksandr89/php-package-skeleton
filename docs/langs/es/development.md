# Desarrollo

Ejecute desde la raíz. Versione el lockfile generado con PHP 8.5. CI resuelve dependencias recientes en PHP 8.3–8.6 (Linux y Windows). PHPStan apunta a PHP 8.3. PHPUnit 12 y 13 comparten las pruebas.

Por ahora ejecute PHP-CS-Fixer con PHP 8.5. Antes de iniciar un paquete o actualizar herramientas, verifique el soporte oficial de PHP estable más reciente en https://cs.symfony.com/; tras comprobar compatibilidad, cambie el control completo. No use ignore-platform-reqs ni omita la comprobación de versión.

## Comandos

```bash
composer install
composer test
composer analyse
composer cs:check
composer check
```

`composer cs:fix` modifica fuentes; `composer coverage` genera diagnóstico local en `.build/` y requiere un controlador de cobertura. Los demás comprueban el proyecto; `composer update` modifica lockfile y vendor. No incluya vendor, .build ni secretos. No suba cobertura a servicios externos.

Tras sustituir la API de ejemplo, actualice la prueba consumer de CI. Si añade dependencias de ejecución, revise las restricciones de repositorios del consumidor.

## Reglas

PER-CS 3.1 + PSR-1, strict_types, identificadores ingleses, comentarios significativos RU y luego EN, tipos nativos, errores explícitos y núcleo independiente de frameworks. Añada dependencias y arquitectura solo por necesidad real. Pruebas deterministas de comportamiento, errores y regresiones.

[README](README.md) · [Contribuir](CONTRIBUTING.md)
