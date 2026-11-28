# Development

Run commands from the repository root. Track the Composer lockfile generated on PHP 8.5. CI separately resolves fresh dependencies on PHP 8.3–8.6 (Linux and Windows). PHPStan targets PHP 8.3. PHPUnit 12 and 13 share the test suite.

Run PHP-CS-Fixer on PHP 8.5 for now. Before starting a new package or updating tools, check official support for the latest stable PHP at https://cs.symfony.com/; move the full gate only after compatibility checks. Do not use ignore-platform-reqs or bypass the formatter version check.

## Commands

```bash
composer install
composer test
composer analyse
composer cs:check
composer check
```

`composer cs:fix` changes sources; `composer coverage` creates local diagnostics in `.build/` and needs a coverage driver. The other commands check the project; `composer update` changes lockfile and vendor. Do not commit vendor, .build or secrets. Never upload coverage externally.

After replacing the example API, update the consumer smoke test in CI. If runtime dependencies are added, review the consumer fixture repository restrictions.

## Rules

PER-CS 3.1 + PSR-1, strict_types, English identifiers, meaningful RU then EN comments, native types, explicit errors and framework-agnostic core. Add dependencies and architecture only for actual needs. Write deterministic behavior, failure and regression tests.

[README](README.md) · [Contributing](CONTRIBUTING.md)
