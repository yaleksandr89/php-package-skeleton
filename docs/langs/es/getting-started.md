# Crear un paquete

<!-- skeleton-only:start -->
Elija una ruta de creación y un modo de inicialización. Deténgase ante errores y verifique el remoto antes del push. Si usa otra rama, coordine GitHub, Git y `--branch`: el inicializador no renombra ramas Git.

## Local-first (preferido)

Descargue el [ZIP de master](https://github.com/yaleksandr89/php-package-skeleton/archive/refs/heads/master.zip), extráigalo en un directorio nuevo y llámelo `my-library`. No use Fork: el paquete necesita historial independiente. Ejecute desde el directorio padre. El inicializador funciona sin `.git`, pero preparar el índice permite revisar los cambios. Nunca ejecute esto en la plantilla original.

```bash
cd my-library && git init -b master && git add -- .
```

## GitHub-first

En la [plantilla](https://github.com/yaleksandr89/php-package-skeleton/generate) elija Use this template → Create a new repository, propietario, nombre `my-library`, visibilidad e Include all branches desactivado. Clone el repositorio nuevo; debe estar limpio y en la rama predeterminada `master` del ejemplo.

```bash
git clone -o github git@github.com:example-owner/my-library.git &&
cd my-library &&
git status &&
git branch --show-current
```

```bash
git switch -c chore/initialize-package
```

## Inicialización

Sustituya `example-owner` y `my-library` por los valores reales y dé una descripción en inglés. Ejecute desde la nueva raíz antes de instalar dependencias. Primero ayuda y vista previa sin escritura; luego aplique por separado. El nombre Composer y namespace se derivan; puede usar `--package`, `--namespace`, `--display`, `--branch`. Sin argumentos, el modo interactivo escribe solo tras `yes`. Si hay una escritura parcial, revise los archivos indicados y no repita. No invoca Git, Composer ni la red.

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

Elija esta alternativa solo en lugar de la vista previa y aplicación.

```bash
php tools/initialize.php
```

## Después de inicializar

Tras `Initialization applied.` revise el diff. El inicializador ya cambió identificadores, quitó enlaces a la portada antigua y el job CI de plantilla; los cuatro archivos siguen presentes. Elimínelos solo del paquete derivado. Si cambia el propietario, revise autoría, atribución de licencia y financiación; no se apropie de enlaces ajenos.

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

En PHP 8.5 actualice el lockfile y ejecute todos los controles. El aviso de PHP-CS-Fixer sobre una versión PHP más nueva no sustituye al CI de compatibilidad. Revise todo el diff preparado tras los controles. Para una biblioteca real sustituya Example, sus pruebas y consumer smoke; adapte metadatos, seis idiomas, seguridad y portadas antes de publicar.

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

## Primer commit y push

Local-first: cree un repositorio GitHub vacío sin README, .gitignore ni LICENSE, conecte el remoto verificado y envíe el primer commit firmado. GitHub-first: el remoto ya existe; envíe la rama, abra un PR a master, fusione tras CI verde y compruebe master. No reescriba el commit inicial de GitHub. No publique la plantilla ni el paquete smoke.

### Local-first

Tras crear el repositorio vacío, configure General, Actions y Security disponibles antes del primer push; después verifique CI y rulesets.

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

## Configuración de GitHub y primer CI

GitHub Template Repository copia archivos, no ajustes, rulesets, permisos Actions, Advanced Security, topics, Social preview, secrets ni variables. Configure el nuevo repositorio según la lista; depende del plan, visibilidad y permisos. No transfiera secretos. Configure General, Actions y Security antes de añadir rulesets de la rama predeterminada tras el primer CI verde (nombres reales de checks).

### General

| Ajuste | Valor |
| --- | --- |
| Issues / Discussions | ON |
| Sponsorships | ON (si hay financiación) |
| Preserve this repository / Enable release immutability | ON |
| Wikis / Projects | OFF |
| Allow merge commits / Automatically delete head branches | ON |
| Allow squash merging / Allow rebase merging / Allow auto-merge | OFF |
| Template repository | OFF (paquete derivado); ON (solo plantilla) |
| Topics / Social preview | Según proyecto |

### Actions → General

| Ajuste | Valor |
| --- | --- |
| Allow OWNER, and select non-OWNER, actions and reusable workflows | ON |
| Allow actions created by GitHub / Allow actions by Marketplace verified creators | OFF |
| Require actions to be pinned to a full-length commit SHA | ON |
| Check, workflow run, status, artifact and log retention | 90 days |
| Require approval for all external contributors | ON |
| Read repository contents and packages permissions | ON |
| Allow GitHub Actions to create and approve pull requests | OFF |

Allow or block specified actions and reusable workflows (CI actual):

```text
actions/checkout@*,
shivammathur/setup-php@*
```

### Rulesets

En Settings → Rulesets elija New branch ruleset para la rama predeterminada y New tag ruleset para `v*` si usa tags de release. En Actions elija la opción con el propietario real; los valores corresponden al CI actual, no a acciones nuevas arbitrarias.

| Ajuste | Proteger rama predeterminada | Protect release tags |
| --- | --- | --- |
| Enforcement status | Active | Active |
| Bypass list | Vacío | Vacío |
| Target | Default branch | `v*` |
| Restrict creations / updates | OFF / OFF | OFF / ON |
| Restrict deletions / Block force pushes | ON / ON | ON / ON |
| Require signed commits | ON | — |
| Require a pull request before merging | ON | — |
| Required approvals (un mantenedor) | 0 | — |
| Allowed merge methods | Merge | — |
| Require status checks to pass | Checks reales exitosos | — |
| Require branches to be up to date before merging | ON | — |
| Require extra approval for unattributed changes / linear history / merge queue / code owner review | OFF | — |

Para el CI actual seleccione los checks siguientes de una ejecución exitosa de GitHub Actions. La plantilla añade dos checks `Template initialization`; el paquete derivado no. Para tags elija Add target → Include by pattern → `v*`.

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

| Ajuste | Valor |
| --- | --- |
| Private vulnerability reporting / Dependency graph / Dependabot alerts | ON |
| Secret Protection / Push protection | ON |
| Automatic dependency submission | Disabled |
| Dependabot security updates / Grouped security updates / Malware alerts | OFF |
| AI Scan for repositories / AI Scan for pull requests / Scan for AI applications | OFF |
| Copilot Autofix / Agentic autofix | OFF |
| CodeQL analysis / Dependabot version updates | Sin configurar |
| Check runs failure threshold | High or higher / Only errors |

Después de configurar Actions ejecute Actions → CI → Run workflow; compruebe también CI del PR y push a la rama predeterminada. Se esperan 10 jobs en el paquete derivado (8 fresh, 1 locked, 1 consumer); la plantilla añade 2 Template initialization. No exija jobs ausentes. Tags y Releases son decisión del propietario; para una versión real use tag anotado firmado en el SHA verificado y Release inmutable. No publique un paquete smoke.

[Desarrollo](development.md) · [README](README.md)
