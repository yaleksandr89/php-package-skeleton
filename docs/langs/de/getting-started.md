# Paket erstellen

<!-- skeleton-only:start -->
Wählen Sie einen Erstellungsweg und einen Initialisierungsmodus. Bei Fehlern stoppen; vor Push den Remote prüfen. Bei anderem Branch GitHub, Git und `--branch` abstimmen: der Initialisierer benennt keine Git-Branches um.

## Local-first (bevorzugt)

Laden Sie das [master-ZIP](https://github.com/yaleksandr89/php-package-skeleton/archive/refs/heads/master.zip) herunter, entpacken Sie es in ein neues Verzeichnis namens `my-library`. Kein Fork: Das Paket braucht eine unabhängige Historie. Führen Sie die Befehle im Elternverzeichnis aus. Der Initialisierer funktioniert ohne `.git`; der vorbereitete Index ermöglicht die Prüfung. Niemals in der ursprünglichen Vorlage ausführen.

```bash
cd my-library && git init -b master && git add -- .
```

## GitHub-first

Wählen Sie auf der [Vorlagenseite](https://github.com/yaleksandr89/php-package-skeleton/generate) Use this template → Create a new repository, Eigentümer, Name `my-library`, Sichtbarkeit; Include all branches bleibt aus. Klonen Sie das neue Repository; der Checkout muss sauber und im Beispiel auf `master` sein.

```bash
git clone -o github git@github.com:example-owner/my-library.git &&
cd my-library &&
git status &&
git branch --show-current
```

```bash
git switch -c chore/initialize-package
```

## Initialisierung

Ersetzen Sie `example-owner` und `my-library` überall durch die echten Werte und geben Sie eine englische Beschreibung an. Aus dem neuen Wurzelverzeichnis vor Installation ausführen. Erst Hilfe und Vorschau ohne Schreibzugriff, dann separat anwenden. Composername und Namespace werden abgeleitet; optional `--package`, `--namespace`, `--display`, `--branch`. Interaktiv ohne Argumente wird erst nach `yes` geschrieben. Bei teilweise fehlgeschlagenem Schreiben gemeldete Dateien prüfen, nicht erneut ausführen. Kein Git-, Composer- oder Netzwerkaufruf.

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

Diese Alternative nur anstelle von Vorschau/Anwenden wählen.

```bash
php tools/initialize.php
```

## Nach der Initialisierung

Nach `Initialization applied.` prüfen Sie den Diff. Der Initialisierer hat Kennungen ersetzt, alte Cover-Links und den Vorlagen-CI-Job entfernt; die vier Dateien bleiben. Entfernen Sie diese nur im abgeleiteten Paket. Bei Eigentümerwechsel Urheberschaft, Lizenznennung und Funding prüfen; keine fremden Links übernehmen.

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

Unter PHP 8.5 Lockfile aktualisieren und alle Prüfungen ausführen. Die PHP-CS-Fixer-Warnung zur neueren PHP-Version ersetzt nicht den Kompatibilitäts-CI. Danach den gesamten gestagten Diff prüfen. Für eine echte Bibliothek Example, Tests und consumer smoke ersetzen; Metadaten, sechs Sprachen, Sicherheit und Cover vor Veröffentlichung anpassen.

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

## Erster Commit und Push

Local-first: leeres GitHub-Repository ohne README, .gitignore oder LICENSE erstellen, geprüften Remote verbinden und ersten signierten Commit pushen. GitHub-first: Remote existiert; Branch pushen, PR nach master öffnen, nach grünem CI mergen und master prüfen. Initialen GitHub-Commit nicht umschreiben. Vorlage und Smoke-Paket nicht veröffentlichen.

### Local-first

Nach Erstellung des leeren GitHub-Repositorys verfügbare General-, Actions- und Security-Einstellungen vor dem ersten Push konfigurieren; danach CI und Rulesets prüfen.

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

## GitHub-Einstellungen und erster CI-Lauf

GitHub Template Repository kopiert Dateien, keine Einstellungen, Rulesets, Actions-Berechtigungen, Advanced Security, Topics, Social preview, Secrets oder Variablen. Neues Repository anhand der Liste konfigurieren; dies hängt von Tarif, Sichtbarkeit und Rechten ab. Keine Secrets übertragen. General, Actions und Security zuerst konfigurieren; Rulesets des Standardbranches nach dem ersten grünen CI hinzufügen (echte Check-Namen).

### General

| Einstellung | Wert |
| --- | --- |
| Issues / Discussions | ON |
| Sponsorships | ON (bei konfiguriertem Funding) |
| Preserve this repository / Enable release immutability | ON |
| Wikis / Projects | OFF |
| Allow merge commits / Automatically delete head branches | ON |
| Allow squash merging / Allow rebase merging / Allow auto-merge | OFF |
| Template repository | OFF (abgeleitetes Paket); ON (nur Vorlage) |
| Topics / Social preview | Projektbezogen |

### Actions → General

| Einstellung | Wert |
| --- | --- |
| Allow OWNER, and select non-OWNER, actions and reusable workflows | ON |
| Allow actions created by GitHub / Allow actions by Marketplace verified creators | OFF |
| Require actions to be pinned to a full-length commit SHA | ON |
| Check, workflow run, status, artifact and log retention | 90 days |
| Require approval for all external contributors | ON |
| Read repository contents and packages permissions | ON |
| Allow GitHub Actions to create and approve pull requests | OFF |

Allow or block specified actions and reusable workflows (aktueller CI):

```text
actions/checkout@*,
shivammathur/setup-php@*
```

### Rulesets

Unter Settings → Rulesets New branch ruleset für den Standardbranch und bei Release-Tags New tag ruleset für `v*` wählen. In Actions die Option mit tatsächlichem Eigentümer wählen; die Werte gelten für den aktuellen CI, nicht beliebige neue Actions.

| Einstellung | Standardbranch schützen | Protect release tags |
| --- | --- | --- |
| Enforcement status | Active | Active |
| Bypass list | Leer | Leer |
| Target | Default branch | `v*` |
| Restrict creations / updates | OFF / OFF | OFF / ON |
| Restrict deletions / Block force pushes | ON / ON | ON / ON |
| Require signed commits | ON | — |
| Require a pull request before merging | ON | — |
| Required approvals (ein Maintainer) | 0 | — |
| Allowed merge methods | Merge | — |
| Require status checks to pass | Tatsächliche erfolgreiche Checks | — |
| Require branches to be up to date before merging | ON | — |
| Require extra approval for unattributed changes / linear history / merge queue / code owner review | OFF | — |

Für den aktuellen CI die folgenden Checks aus einem erfolgreichen GitHub-Actions-Lauf auswählen. Die Vorlage benötigt zusätzlich zwei `Template initialization`-Checks; das abgeleitete Paket nicht. Für Tags Add target → Include by pattern → `v*` wählen.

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

| Einstellung | Wert |
| --- | --- |
| Private vulnerability reporting / Dependency graph / Dependabot alerts | ON |
| Secret Protection / Push protection | ON |
| Automatic dependency submission | Disabled |
| Dependabot security updates / Grouped security updates / Malware alerts | OFF |
| AI Scan for repositories / AI Scan for pull requests / Scan for AI applications | OFF |
| Copilot Autofix / Agentic autofix | OFF |
| CodeQL analysis / Dependabot version updates | Nicht eingerichtet |
| Check runs failure threshold | High or higher / Only errors |

Nach Actions-Konfiguration Actions → CI → Run workflow starten; auch PR- und Push-CI des Standardbranches prüfen. Im abgeleiteten Paket 10 Jobs erwarten (8 fresh, 1 locked, 1 consumer); die Vorlage hat 2 zusätzliche Template initialization. Keine fehlenden Jobs verlangen. Tags und Releases sind Eigentümerentscheidung; für echte Releases signierten annotierten Tag auf verifiziertem SHA und unveränderliches Release verwenden. Smoke-Paket nicht veröffentlichen.

[Entwicklung](development.md) · [README](README.md)
