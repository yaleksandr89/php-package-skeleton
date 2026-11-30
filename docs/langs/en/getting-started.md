# Creating a package

<!-- skeleton-only:start -->
Choose one creation path and one initializer mode. Stop on any error; verify the remote before pushing. If using another branch, align GitHub, Git and `--branch`: the initializer does not rename Git branches.

## Local-first (preferred)

Download the [master ZIP](https://github.com/yaleksandr89/php-package-skeleton/archive/refs/heads/master.zip), extract into a new directory and name it `my-library`. Do not fork: the new package needs independent history. Run the following from the parent directory. The initializer works without `.git`, but preparing the index lets you review changes. Never run these commands inside the original skeleton.

```bash
cd my-library && git init -b master && git add -- .
```

## GitHub-first

On the [template page](https://github.com/yaleksandr89/php-package-skeleton/generate), choose Use this template → Create a new repository, select owner, `my-library`, visibility, and leave Include all branches off. Clone the new repository itself; expect a clean checkout and default branch `master` in this example.

```bash
git clone -o github git@github.com:example-owner/my-library.git &&
cd my-library &&
git status &&
git branch --show-current
```

```bash
git switch -c chore/initialize-package
```

## Initialization

Replace `example-owner` and `my-library` throughout with the actual new owner and repository; provide an English description. Run from the new root before installing dependencies. First show help and preview (no writes), then apply separately. Composer name and namespace are derived; override with `--package`, `--namespace`, `--display`, `--branch` if needed. Interactive mode without arguments writes only after `yes`. On a partial write failure inspect the reported changed files; do not retry. The initializer invokes no Git, Composer or network.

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

Choose this alternative only instead of preview/apply.

```bash
php tools/initialize.php
```

## After initialization

After `Initialization applied.` review the diff. The initializer has replaced identifiers, removed the old cover links and removed the template-specific CI job; the four files themselves remain. Remove them only in the derived package, never the source template. When changing owner, review authorship, license attribution and funding; do not claim another owner’s links.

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

On PHP 8.5 refresh the lockfile and run the full gate. The PHP-CS-Fixer warning about a newer PHP version does not replace compatibility CI. Review the entire staged diff after checks. For a real library replace Example and its tests/consumer smoke, adapt metadata, six locales, security policy and covers before public release.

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

## First commit and push

Local-first: create an empty GitHub repository without README, .gitignore or LICENSE, connect the verified remote and push the signed first commit. GitHub-first: the remote already exists; push the branch and open a PR to master, merge after green CI and check master. Do not rewrite the initial GitHub commit. Do not publish the template or temporary smoke package.

### Local-first

After creating an empty GitHub repository, configure available General, Actions and Security settings before the first push; then verify CI and rulesets.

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

## GitHub settings and first CI

GitHub Template Repository copies files, not settings, rulesets, Actions permissions, Advanced Security, topics, Social preview, secrets or variables. Configure the new repository using the checklist below; administration depends on plan, visibility and permissions. Do not transfer secrets. Set General, Actions and Security first; add default-branch rulesets after the first green CI (use actual check names).

### General

| Setting | Value |
| --- | --- |
| Issues / Discussions | ON |
| Sponsorships | ON (if funding is configured) |
| Preserve this repository / Enable release immutability | ON |
| Wikis / Projects | OFF |
| Allow merge commits / Automatically delete head branches | ON |
| Allow squash merging / Allow rebase merging / Allow auto-merge | OFF |
| Template repository | OFF (derived package); ON (template only) |
| Topics / Social preview | Project-specific |

### Actions → General

| Setting | Value |
| --- | --- |
| Allow OWNER, and select non-OWNER, actions and reusable workflows | ON |
| Allow actions created by GitHub / Allow actions by Marketplace verified creators | OFF |
| Require actions to be pinned to a full-length commit SHA | ON |
| Check, workflow run, status, artifact and log retention | 90 days |
| Require approval for all external contributors | ON |
| Read repository contents and packages permissions | ON |
| Allow GitHub Actions to create and approve pull requests | OFF |

Allow or block specified actions and reusable workflows (current CI):

```text
actions/checkout@*,
shivammathur/setup-php@*
```

### Rulesets

In Settings → Rulesets choose New branch ruleset for the default branch and New tag ruleset for `v*` if using release tags. In Actions select the option naming the actual owner; the values below apply to the current CI, not arbitrary new actions.

| Setting | Protect default branch | Protect release tags |
| --- | --- | --- |
| Enforcement status | Active | Active |
| Bypass list | Empty | Empty |
| Target | Default branch | `v*` |
| Restrict creations / updates | OFF / OFF | OFF / ON |
| Restrict deletions / Block force pushes | ON / ON | ON / ON |
| Require signed commits | ON | — |
| Require a pull request before merging | ON | — |
| Required approvals (solo maintainer) | 0 | — |
| Allowed merge methods | Merge | — |
| Require status checks to pass | Actual successful checks | — |
| Require branches to be up to date before merging | ON | — |
| Require extra approval for unattributed changes / linear history / merge queue / code owner review | OFF | — |

For the current CI select the following checks from a successful GitHub Actions run. The template additionally requires two `Template initialization` checks; a derived package does not. For tags choose Add target → Include by pattern → `v*`.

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

| Setting | Value |
| --- | --- |
| Private vulnerability reporting / Dependency graph / Dependabot alerts | ON |
| Secret Protection / Push protection | ON |
| Automatic dependency submission | Disabled |
| Dependabot security updates / Grouped security updates / Malware alerts | OFF |
| AI Scan for repositories / AI Scan for pull requests / Scan for AI applications | OFF |
| Copilot Autofix / Agentic autofix | OFF |
| CodeQL analysis / Dependabot version updates | Not configured |
| Check runs failure threshold | High or higher / Only errors |

After configuring Actions, run Actions → CI → Run workflow; verify PR and default-branch push CI too. Expect 10 jobs for a derived library (8 fresh, 1 locked, 1 consumer); the template itself has 2 additional Template initialization jobs. Do not require absent jobs. Tags and Releases are an owner decision; for a real release use a signed annotated tag on the verified SHA and an immutable Release. Do not publish a temporary smoke package.

[Development](development.md) · [README](README.md)
