# Paket erstellen

<!-- skeleton-only:start -->
## Local-first (bevorzugt)

Laden Sie das ZIP des Standardbranches von GitHub herunter und entpacken Sie es in ein neues leeres Verzeichnis. Kein Fork: Das künftige Paket braucht eine unabhängige Historie. Starten Sie den Initialisierer vor Entwicklung und Installation der Abhängigkeiten.

## GitHub-first

Wählen Sie auf der Vorlagenseite Use this template → Create a new repository und klonen Sie das neue Repository. Prüfen Sie den sauberen Checkout; initialisieren Sie vor Installation der Abhängigkeiten. Das Repository hat eine eigene Identität und Historie.

## Initialisierung

Der Initialisierer fragt GitHub-Eigentümer, Repositoryname, Composername, Namespace, Anzeigename, englische Beschreibung und Standardbranch ab. Er zeigt den Plan und schreibt nur nach ausdrücklicher Bestätigung. Er ruft weder Git noch Composer oder das Netzwerk auf. Verwenden Sie eine saubere Kopie; bei Schreibfehlern prüfen Sie die gemeldeten Dateien und wiederholen den Vorgang nicht auf einem Teilergebnis.

```bash
php tools/initialize.php
```

## Nach der Initialisierung

Prüfen Sie den Diff. Entfernen Sie den einmaligen Initialisierer, seine Tests, die Vorlagen-CI-Prüfung, das alte Titelbild und übrige Vorlagenanleitungen in einer vereinbarten Git-Änderung. Aktualisieren Sie unter PHP 8.5 das Lockfile und führen Sie die Prüfungen aus. Ersetzen Sie das Beispiel durch die echte API; passen Sie Metadaten, sechs Sprachen, Sicherheitsrichtlinie und Titelbilder vor einer Veröffentlichung an.

Bei einem Eigentümerwechsel Urheberschaft, Lizenznennung und Funding prüfen. Funding-Links des ursprünglichen Eigentümers dürfen keinem anderen Eigentümer automatisch zugewiesen werden.
<!-- skeleton-only:end -->

```bash
composer update --prefer-dist
composer check
```

## GitHub und erster CI-Lauf

<!-- skeleton-only:start -->
Local-first: Der Eigentümer initialisiert Git mit master (oder dem vereinbarten Branch), erstellt einen signierten Commit und ein leeres GitHub-Repository ohne README/Lizenz, fügt den bestätigten Remote hinzu und pusht. GitHub-first nutzt den Checkout des neuen Repositorys. Einstellungen werden nicht automatisch übernommen: Issues, Discussions, Private vulnerability reporting, dependency graph und push protection soweit verfügbar aktivieren; Actions nur lesend und nur tatsächlich genutzte SHA-fixierte Actions zulassen. Nach dem ersten grünen Push den Standardbranch schützen: Require signed commits, Require a pull request before merging, Require status checks to pass, Require branches to be up to date before merging; null Freigaben für einen einzelnen Maintainer. PR und manuellen CI-Lauf prüfen. Template repository nur für die Vorlage aktivieren. Social preview separat einstellen. Vorlage und Smoke-Paket nicht veröffentlichen.
<!-- skeleton-only:end -->

[Entwicklung](development.md) · [README](README.md)
