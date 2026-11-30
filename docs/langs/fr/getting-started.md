# Créer un paquet

<!-- skeleton-only:start -->
Choisissez un parcours de création et un mode d’initialisation. Arrêtez-vous à toute erreur ; vérifiez le remote avant le push. Pour une autre branche, alignez GitHub, Git et `--branch` : l’initialiseur ne renomme pas les branches Git.

## Local-first (préféré)

Téléchargez le [ZIP master](https://github.com/yaleksandr89/php-package-skeleton/archive/refs/heads/master.zip), extrayez-le dans un nouveau dossier nommé `my-library`. Ne faites pas de fork : le paquet doit avoir un historique indépendant. Exécutez depuis le dossier parent. L’initialiseur fonctionne sans `.git`, mais préparer l’index facilite la revue. Ne lancez jamais ces commandes dans le modèle original.

```bash
cd my-library && git init -b master && git add -- .
```

## GitHub-first

Sur la [page du modèle](https://github.com/yaleksandr89/php-package-skeleton/generate), choisissez Use this template → Create a new repository, propriétaire, nom `my-library`, visibilité et laissez Include all branches désactivé. Clonez le nouveau dépôt ; le checkout doit être propre sur `master` dans cet exemple.

```bash
git clone -o github git@github.com:example-owner/my-library.git &&
cd my-library &&
git status &&
git branch --show-current
```

```bash
git switch -c chore/initialize-package
```

## Initialisation

Remplacez `example-owner` et `my-library` par les valeurs réelles et fournissez une description anglaise. Exécutez depuis la nouvelle racine avant les dépendances. Affichez l’aide et la prévisualisation sans écriture, puis appliquez séparément. Nom Composer et namespace sont dérivés ; options `--package`, `--namespace`, `--display`, `--branch` si nécessaire. Sans arguments, le mode interactif écrit seulement après `yes`. En cas d’écriture partielle, inspectez les fichiers signalés sans relancer. Aucun appel Git, Composer ou réseau.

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

Choisissez cette alternative uniquement à la place de prévisualisation/application.

```bash
php tools/initialize.php
```

## Après initialisation

Après `Initialization applied.` examinez le diff. L’initialiseur a remplacé les identifiants, supprimé les liens vers l’ancienne couverture et le job CI du modèle ; les quatre fichiers restent. Supprimez-les uniquement dans le paquet dérivé. Si le propriétaire change, vérifiez auteurs, attribution de licence et financement ; ne reprenez pas les liens d’autrui.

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

Sous PHP 8.5 actualisez le lockfile et lancez tous les contrôles. L’avertissement PHP-CS-Fixer sur une version PHP plus récente ne remplace pas le CI de compatibilité. Examinez tout le diff indexé après les contrôles. Pour une bibliothèque réelle remplacez Example, ses tests et consumer smoke ; adaptez métadonnées, six langues, sécurité et couvertures avant publication.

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

## Premier commit et push

Local-first : créez un dépôt GitHub vide sans README, .gitignore ni LICENSE, connectez le remote vérifié et poussez le premier commit signé. GitHub-first : le remote existe ; poussez la branche, ouvrez un PR vers master, fusionnez après CI vert et vérifiez master. Ne réécrivez pas le commit initial GitHub. Ne publiez ni modèle ni paquet smoke.

### Local-first

Après création du dépôt vide, configurez General, Actions et Security disponibles avant le premier push ; vérifiez ensuite CI et rulesets.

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

## Réglages GitHub et premier CI

GitHub Template Repository copie les fichiers, pas les réglages, rulesets, permissions Actions, Advanced Security, topics, Social preview, secrets ni variables. Configurez le nouveau dépôt selon la liste ; cela dépend du plan, de la visibilité et des droits. Ne transférez pas de secrets. Configurez General, Actions et Security avant les rulesets de la branche par défaut après le premier CI vert (noms réels des checks).

### General

| Réglage | Valeur |
| --- | --- |
| Issues / Discussions | ON |
| Sponsorships | ON (si financement configuré) |
| Preserve this repository / Enable release immutability | ON |
| Wikis / Projects | OFF |
| Allow merge commits / Automatically delete head branches | ON |
| Allow squash merging / Allow rebase merging / Allow auto-merge | OFF |
| Template repository | OFF (paquet dérivé); ON (modèle uniquement) |
| Topics / Social preview | Selon le projet |

### Actions → General

| Réglage | Valeur |
| --- | --- |
| Allow OWNER, and select non-OWNER, actions and reusable workflows | ON |
| Allow actions created by GitHub / Allow actions by Marketplace verified creators | OFF |
| Require actions to be pinned to a full-length commit SHA | ON |
| Check, workflow run, status, artifact and log retention | 90 days |
| Require approval for all external contributors | ON |
| Read repository contents and packages permissions | ON |
| Allow GitHub Actions to create and approve pull requests | OFF |

Allow or block specified actions and reusable workflows (CI actuel):

```text
actions/checkout@*,
shivammathur/setup-php@*
```

### Rulesets

Dans Settings → Rulesets, choisissez New branch ruleset pour la branche par défaut et New tag ruleset pour `v*` si vous utilisez des tags de release. Dans Actions choisissez l’option nommant le propriétaire réel ; les valeurs concernent le CI actuel, pas de nouvelles actions quelconques.

| Réglage | Protéger la branche par défaut | Protect release tags |
| --- | --- | --- |
| Enforcement status | Active | Active |
| Bypass list | Vide | Vide |
| Target | Default branch | `v*` |
| Restrict creations / updates | OFF / OFF | OFF / ON |
| Restrict deletions / Block force pushes | ON / ON | ON / ON |
| Require signed commits | ON | — |
| Require a pull request before merging | ON | — |
| Required approvals (mainteneur seul) | 0 | — |
| Allowed merge methods | Merge | — |
| Require status checks to pass | Checks réels réussis | — |
| Require branches to be up to date before merging | ON | — |
| Require extra approval for unattributed changes / linear history / merge queue / code owner review | OFF | — |

Pour le CI actuel sélectionnez les checks suivants dans un run GitHub Actions réussi. Le modèle requiert deux checks `Template initialization` supplémentaires ; le paquet dérivé non. Pour les tags choisissez Add target → Include by pattern → `v*`.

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

| Réglage | Valeur |
| --- | --- |
| Private vulnerability reporting / Dependency graph / Dependabot alerts | ON |
| Secret Protection / Push protection | ON |
| Automatic dependency submission | Disabled |
| Dependabot security updates / Grouped security updates / Malware alerts | OFF |
| AI Scan for repositories / AI Scan for pull requests / Scan for AI applications | OFF |
| Copilot Autofix / Agentic autofix | OFF |
| CodeQL analysis / Dependabot version updates | Non configuré |
| Check runs failure threshold | High or higher / Only errors |

Après configuration Actions, lancez Actions → CI → Run workflow ; vérifiez aussi CI du PR et du push sur la branche par défaut. Attendez 10 jobs dans le paquet dérivé (8 fresh, 1 locked, 1 consumer) ; le modèle ajoute 2 Template initialization. N’exigez pas de jobs absents. Tags et Releases relèvent du propriétaire ; pour une vraie version, tag annoté signé sur SHA vérifié et Release immuable. Ne publiez pas de paquet smoke.

[Développement](development.md) · [README](README.md)
