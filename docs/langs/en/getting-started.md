# Creating a package

<!-- skeleton-only:start -->
## Local-first (preferred)

Download the default-branch ZIP from GitHub and extract it into a new empty directory. Do not fork: the future package needs independent history. Run the initializer before development and dependency installation.

## GitHub-first

On the template page, choose Use this template → Create a new repository and clone the new repository. Ensure a clean checkout; run the initializer before installing dependencies. The new repository has its own identity and history.

## Initialization

The initializer asks for GitHub owner, repository name, Composer name, namespace, display name, English description and default branch. It previews the plan by default and writes only on explicit confirmation. It does not invoke Git, Composer or the network. Use a clean copy; on write failure inspect the reported changed files and do not retry over a partial result.

```bash
php tools/initialize.php
```

## After initialization

Review the diff. Remove the one-time initializer, its tests and template CI check, old cover and remaining template setup instructions in an agreed Git batch. On PHP 8.5 refresh the lockfile and run checks. Replace the example with the actual API and adapt metadata, all six locales, security policy and covers before a public release.

When changing the owner, review authorship, license attribution and funding. The original owner’s funding links must not be automatically assigned to a different owner.
<!-- skeleton-only:end -->

```bash
composer update --prefer-dist
composer check
```

## GitHub and first CI

<!-- skeleton-only:start -->
For local-first, the owner initializes Git with master (or the agreed branch), creates a signed commit and an empty GitHub repository without README/license, adds the confirmed remote and pushes. For GitHub-first use the new repository checkout. Settings are not automatically inherited: enable Issues, Discussions, Private vulnerability reporting, dependency graph and push protection where available; configure read-only Actions and allow only actual SHA-pinned actions. After the first green push, protect the default branch: Require signed commits, Require a pull request before merging, Require status checks to pass, Require branches to be up to date before merging; zero approvals for a solo maintainer. Verify PR and manual CI. Enable Template repository only for the template. Set Social preview separately. Do not publish the template or smoke package.
<!-- skeleton-only:end -->

[Development](development.md) · [README](README.md)
