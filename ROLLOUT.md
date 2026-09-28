# Rollout status

Audit of 2026-09-25 against the 16 own TYPO3 extensions (forks excluded). Suggested order: repos close to the standard first, legacy last.

Findings that affect several repos:

* Functional tests exist in 8 repos, but in typo3-routing, typo3-routing-mcp and typo3-pagetree-facets `composer test` runs unit tests only. The reusable workflow calls `composer test`, so their functional suites never run in the CI matrix (pagetree-facets at least includes them in `test:coverage`)
* `Tests/CGL/composer.json`: 8 of 12 are structurally identical (same tools, same scripts). Real deviations: dump-server, environment-indicator, backend-themes, mcp-server-content-planner
* `.editorconfig` and `.gitattributes` differ semantically in most repos; `.gitattributes` export-ignore lists are incomplete in several

## Wave 1: close to the standard

| Repository | Findings |
|------------|----------|
| typo3-routing | Reference. Functional tests not in CI. CONTRIBUTING lists undefined linters (`lint:language`, `lint:typoscript`, `lint:yaml`) and `ddev install 11/12`. Custom unit bootstrap (keep) |
| typo3-routing-mcp | Functional tests not in CI. Custom unit bootstrap (keep) |
| typo3-request-profiler | `FunctionalTests.xml` → `phpunit.functional.xml` |
| typo3-file-sync | Extra DDEV service `remote-server` (keep) |
| typo3-ai-mate | `FunctionalTests.xml` → `phpunit.functional.xml` |
| typo3-mcp-server-content-planner | Functional tests only, no `composer.lock`, no `CODE_OF_CONDUCT.md`, `maglnet/composer-require-checker` inside `Tests/CGL` |

## Wave 2: docs and tooling

| Repository | Findings |
|------------|----------|
| typo3-pagetree-facets | Functional tests not in `composer test`. Rector uses `UP_TO_TYPO3_14` while supporting 13 (would migrate the v13 path to v14 APIs). Constraint `^13.4.0 \|\| ^14.3.6`, but the matrix also tests `14.0`, which resolves to the same 14.3.x as the `14.3` entry. Markdown in `Documentation/` → `docs/`, screenshots `.github/assets/` → `docs/images/`. `Compatibility\V13` is the reference for CONVENTIONS. JS tooling outside template scope (keep) |
| typo3-dump-server | `composer cgl lint` fails: `lint:typoscript` referenced but not defined. Markdown in `Documentation/` → `docs/`. Supports TYPO3 11–14: template covers 13/14 only, decide first |
| typo3-environment-indicator | `composer cgl lint` fails: `lint:typoscript` referenced but not defined. `Documentation/` is RST for docs.typo3.org: keep |
| typo3-letter-avatar | Markdown in `Documentation/` → `docs/`, has `AGENTS.md` and `CHANGELOG.md` (keep) |
| typo3-solr-dashboard-widgets | `Documentation/` only holds images → `docs/images/`, extra DDEV service `solr` (keep) |
| typo3-backend-themes | `LICENSE` → `LICENSE.md`, `Documentation/` only holds images → `docs/images/`, constraint `^14.3.6` |

## Wave 3: legacy

| Repository | Findings |
|------------|----------|
| typo3-heatmap | Root CGL configs, no `Tests/CGL`, TYPO3 `^12.0 \|\| ^13.0`, PHP max 8.4, JS tooling |
| typo3-natural-language-query | Root CGL configs, no `.github`, no `composer.lock`, no license in `composer.json` |
| typo3-todo-list | Vendor `kmi/`, root CGL configs, no `.github`, Svelte build tooling |
| typo3-eval-additions | Vendor `kmi/`, no `.github`, no `ext_emconf.php`, no license in `composer.json` |

For wave 3, decide per repo first: adopt, archive, or leave as is.
