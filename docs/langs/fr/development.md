# Développement

Exécutez depuis la racine. Versionnez le lockfile Composer généré avec PHP 8.5. CI résout séparément les dépendances récentes compatibles sous PHP 8.3–8.6 (Linux et Windows). PHPStan cible PHP 8.3. PHPUnit 12 et 13 partagent les tests.

Exécutez PHP-CS-Fixer sous PHP 8.5 pour l’instant. Avant un nouveau paquet ou une mise à jour des outils, vérifiez la prise en charge officielle du dernier PHP stable sur https://cs.symfony.com/ ; migrez le contrôle complet après vérification de compatibilité. N’utilisez pas ignore-platform-reqs et ne contournez pas le contrôle de version du formateur.

## Commandes

```bash
composer install
composer test
composer analyse
composer cs:check
composer check
```

`composer cs:fix` modifie les sources ; `composer coverage` génère un diagnostic local dans `.build/` et nécessite un pilote de couverture. Les autres commandes vérifient le projet ; `composer update` modifie lockfile et vendor. Ne commitez ni vendor, ni .build, ni secrets. N’envoyez pas la couverture à un service externe.

Après remplacement de l’API exemple, actualisez le test consumer en CI. Si des dépendances d’exécution sont ajoutées, revoyez les restrictions de dépôts du consommateur.

## Règles

PER-CS 3.1 + PSR-1, strict_types, identifiants anglais, commentaires utiles RU puis EN, types natifs, erreurs explicites et cœur indépendant des frameworks. Ajoutez dépendances et architecture uniquement pour un besoin réel. Tests déterministes des comportements, erreurs et régressions.

[README](README.md) · [Contribuer](CONTRIBUTING.md)
