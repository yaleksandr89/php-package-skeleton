# Entwicklung

Führen Sie die Befehle im Repository-Stamm aus. Versionieren Sie das unter PHP 8.5 erzeugte Composer-Lockfile. CI löst separat aktuelle kompatible Abhängigkeiten unter PHP 8.3–8.6 auf (Linux und Windows). PHPStan zielt auf PHP 8.3. PHPUnit 12 und 13 verwenden denselben Testsatz.

PHP-CS-Fixer vorerst unter PHP 8.5 ausführen. Vor einem neuen Paket oder Tool-Update die offizielle Unterstützung des neuesten stabilen PHP unter https://cs.symfony.com/ prüfen; das vollständige Gate erst nach Kompatibilitätsprüfung verschieben. Kein ignore-platform-reqs oder Umgehen der Versionsprüfung des Formatierers.

## Befehle

```bash
composer install
composer test
composer analyse
composer cs:check
composer check
```

`composer cs:fix` verändert Quellen; `composer coverage` erzeugt lokale Diagnosen in `.build/` und benötigt einen Coverage-Treiber. Andere Befehle prüfen das Projekt; `composer update` verändert Lockfile und vendor. Vendor, .build und Geheimnisse nicht committen. Coverage nicht extern hochladen.

Nach dem Ersetzen der Beispiel-API den Consumer-Smoke-Test im CI aktualisieren. Werden Runtime-Abhängigkeiten hinzugefügt, die Repository-Einschränkungen der Consumer-Fixture überprüfen.

## Regeln

PER-CS 3.1 + PSR-1, strict_types, englische Bezeichner, sinnvolle RU- dann EN-Kommentare, native Typen, explizite Fehler und framework-unabhängiger Kern. Abhängigkeiten und Architektur nur bei tatsächlichem Bedarf. Deterministische Verhaltens-, Fehler- und Regressionstests schreiben.

[README](README.md) · [Mitwirken](CONTRIBUTING.md)
