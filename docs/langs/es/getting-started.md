# Crear un paquete

<!-- skeleton-only:start -->
## Local-first (preferido)

Descargue el ZIP de la rama predeterminada en GitHub y extráigalo en un directorio nuevo y vacío. No use Fork: el paquete necesita historial independiente. Ejecute el inicializador antes de desarrollar e instalar dependencias.

## GitHub-first

En la plantilla elija Use this template → Create a new repository y clone el nuevo repositorio. Asegúrese de que esté limpio; inicialice antes de instalar dependencias. El repositorio tiene identidad e historial propios.

## Inicialización

El inicializador solicita propietario de GitHub, nombre del repositorio, nombre de Composer, namespace, nombre visible, descripción en inglés y rama predeterminada. Muestra el plan y escribe solo con confirmación explícita. No invoca Git, Composer ni la red. Use una copia limpia; si falla la escritura, revise los archivos modificados indicados y no repita sobre un resultado parcial.

```bash
php tools/initialize.php
```

## Después de inicializar

Revise el diff. Retire el inicializador, sus pruebas y CI de plantilla, la portada antigua y las instrucciones restantes en un cambio Git acordado. En PHP 8.5 actualice el lockfile y ejecute las comprobaciones. Sustituya el ejemplo por la API real y adapte metadatos, seis idiomas, política de seguridad y portadas antes de una versión pública.

Al cambiar el propietario, revise autoría, atribución de licencia y financiación. No asigne automáticamente los enlaces de financiación del propietario original a otro propietario.
<!-- skeleton-only:end -->

```bash
composer update --prefer-dist
composer check
```

## GitHub y primer CI

<!-- skeleton-only:start -->
En local-first el propietario inicializa Git con master (o la rama acordada), crea un commit firmado y un repositorio GitHub vacío sin README/licencia, añade el remoto confirmado y hace push. En GitHub-first use el checkout del nuevo repositorio. Los ajustes no se heredan automáticamente: active Issues, Discussions, Private vulnerability reporting, dependency graph y push protection según disponibilidad; Actions de solo lectura y solo acciones utilizadas fijadas por SHA. Tras el primer push verde proteja la rama: Require signed commits, Require a pull request before merging, Require status checks to pass, Require branches to be up to date before merging; cero aprobaciones para un único mantenedor. Verifique PR y CI manual. Active Template repository solo en la plantilla. Configure Social preview por separado. No publique la plantilla ni el paquete smoke.
<!-- skeleton-only:end -->

[Desarrollo](development.md) · [README](README.md)
