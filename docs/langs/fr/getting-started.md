# Créer un paquet

<!-- skeleton-only:start -->
## Local-first (préféré)

Téléchargez le ZIP de la branche par défaut depuis GitHub et extrayez-le dans un nouveau répertoire vide. Ne faites pas de fork : le futur paquet doit avoir un historique indépendant. Lancez l’initialiseur avant le développement et l’installation des dépendances.

## GitHub-first

Sur le modèle, choisissez Use this template → Create a new repository, puis clonez le nouveau dépôt. Vérifiez que le checkout est propre ; initialisez avant d’installer les dépendances. Le dépôt a sa propre identité et son historique.

## Initialisation

L’initialiseur demande le propriétaire GitHub, le dépôt, le nom Composer, le namespace, le nom affiché, la description anglaise et la branche par défaut. Il affiche le plan et n’écrit qu’après confirmation explicite. Il n’appelle ni Git, ni Composer, ni le réseau. Utilisez une copie propre ; en cas d’échec d’écriture, examinez les fichiers signalés et ne relancez pas sur un résultat partiel.

```bash
php tools/initialize.php
```

## Après initialisation

Vérifiez le diff. Retirez l’initialiseur à usage unique, ses tests, le contrôle CI du modèle, l’ancienne couverture et les instructions restantes dans un changement Git convenu. Sous PHP 8.5, actualisez le lockfile et lancez les contrôles. Remplacez l’exemple par l’API réelle et adaptez métadonnées, six langues, sécurité et couvertures avant publication.

En cas de changement de propriétaire, vérifiez les auteurs, l’attribution de licence et le financement. Les liens de financement du propriétaire initial ne doivent pas être automatiquement attribués à un autre.
<!-- skeleton-only:end -->

```bash
composer update --prefer-dist
composer check
```

## GitHub et premier CI

<!-- skeleton-only:start -->
En local-first le propriétaire initialise Git avec master (ou la branche convenue), crée un commit signé et un dépôt GitHub vide sans README/licence, ajoute le remote confirmé et pousse. En GitHub-first utilisez le checkout du nouveau dépôt. Les réglages ne sont pas hérités automatiquement : activez Issues, Discussions, Private vulnerability reporting, dependency graph et push protection selon disponibilité ; Actions en lecture seule et uniquement les actions réellement utilisées fixées par SHA. Après le premier push vert, protégez la branche : Require signed commits, Require a pull request before merging, Require status checks to pass, Require branches to be up to date before merging ; zéro approbation pour un mainteneur seul. Vérifiez PR et CI manuel. Activez Template repository uniquement pour le modèle. Configurez Social preview séparément. Ne publiez ni le modèle ni le paquet smoke.
<!-- skeleton-only:end -->

[Développement](development.md) · [README](README.md)
