# Rollout status

Audit of 2026-12-03, inventory of 2026-12-04 below: fresh clones of `main` of every maintained extension, compared against this template (forks and archived repositories excluded). A dash means no gap was found by the automated check; a manual review can still find more.

Gaps that affect almost every repository:

* Only the repositories under Done have a `.copier-answers.yml`, so `copier update` cannot reach them yet. Adopting means `copier copy --overwrite` once (see `AGENTS.md`)
* reusable-github-actions pins are mixed: `pr-labels.yml` is on 1.1.0, the other workflows mostly on 1.0.0. The template pins 1.1.1 everywhere, and Renovate raises existing pins to it (typo3-routing got the update on 2026-12-04). `pr-labels.yml` has to trigger on `pull_request`, `pull_request_target` is blocked (reusable-github-actions#116)
* `security.yml` still runs on `push: '**'` in most repositories, also where `cgl.yml` and `tests.yml` already follow the trigger convention
* `extra.typo3/cms.version` and `providesPackages` are missing in 13 repositories, so their functional tests report the `ext_emconf.php` deprecation on TYPO3 14.3
* Template 0.3.0 (translation check) is applied to every adopted extension since 2026-12-23. typo3-routing, typo3-request-profiler and typo3-routing-mcp leave the check out, their only key is the placeholder `extension.title`. typo3-translation-validator runs `lint:translations` without `translations.yml`, because the reusable workflow would require the package into itself. Repositories with an orphan `--fail-on=missing` level keep it
* Renovate opens `copier update` pull requests and commits conflicts with their merge markers, which leaves `composer.json` invalid. Replace such a pull request with a local `copier update`
* In a git worktree the EditorConfig lint fails inside DDEV, since the container cannot resolve the git directory. Run `cgl lint` on the host there

## Done

| Repository | Template | Notes |
|------------|----------|-------|
| typo3-letterbox | 0.3.0 | konradmichalik/typo3-letterbox#7, updates in #9, #10, #11, #24. 60 findings of preset 0.7 and the ttt rule in the baseline (15 exception codes out of range, 2 duplicates, 6 direct time calls, complexity), `phpstan.typo3-13.neon` for the v14-only code paths, `php_unit_strict` off, `*.mbox` fixtures exempt from EditorConfig. 0.3.0 in #36 |
| typo3-routing | 0.3.0 | konradmichalik/typo3-routing#243, updates in #244, #245. Lock on TYPO3 13.4, so the extra SCA runs against 14.3. 3 phpstan-phpunit findings in the baseline. 0.3.0 in #273 |
| typo3-request-profiler | 0.3.0 | konradmichalik/typo3-request-profiler#94, updates in #95, #102. PHPStan level max, 49 findings in `Tests/Functional` in the baseline, scoped ignore for the `guzzlehttp/promises` 3 typing of `then()`, Rector skips constructor injection in tests. 0.3.0 in #109 |
| typo3-pagetree-facets | 0.3.0 | konradmichalik/typo3-pagetree-facets#88. Lock and CGL on PHP 8.4 (no `config.platform`), PHP 8.6 excluded until version-bumper allows it, JavaScript job, `Documentation/` moved to `docs/`. The 0.1.4 EditorConfig section is already in place. 0.3.0 in #109 |
| typo3-routing-mcp | 0.3.0 | konradmichalik/typo3-routing-mcp#67, update in #73. Dead code detection and ttt rule added, scoped ignore for reflection-only fixtures, README-only documentation. 0.3.0 in #80 |
| typo3-solr-dashboard-widgets | 0.3.0 | konradmichalik/typo3-solr-dashboard-widgets#46. TYPO3 floor raised to 13.4, which EXT:solr requires anyway. Lock on TYPO3 13.4, so the extra SCA runs against 14.3. Unit tests only. Screenshots moved to `docs/images/`, `/docs` export-ignored. Fixed six missing German labels and the pcov package in `.ddev/config.yaml`. 0.3.0 in #58 |
| typo3-outbound | 0.3.0 | konradmichalik/typo3-outbound#14, update in #18. PHP up to 8.5, TYPO3 14.0 kept in the matrix, vendor bundling, `phpstan.typo3-13.neon` for the cache backend constructor. EditorConfig exempts `Resources/Private/Libs/` and recorded responses. ttt findings in tests are in the baseline as follow-up. 0.3.0 in #53 |
| typo3-file-sync | 0.3.0 | konradmichalik/typo3-file-sync#110, update in #117. Lock on TYPO3 13.4, extra SCA against 14.3 with `phpstan.typo3-14.neon` for two 14.3 deprecations kept for v13, CGL on PHP 8.4, PHPStan pin `~2.3.7` (Rector crash with 2.4.0) replaced by Rector 2.9.3 and PHPStan 2.4 in #117, dead code test excluder enabled. pcov directory fixed in `.ddev/php/pcov.ini`. 0.3.0 in #127 |
| typo3-backend-themes | 0.3.0 | konradmichalik/typo3-backend-themes#41. TYPO3 14 only, Rector level 14 migrated two TCA tab labels. PHP stays at 8.5 in `ext_emconf.php`, README and CI because `konradmichalik/php-color` does not support 8.6. Vendor bundle `Resources/Private/Libs` stays git-ignored, screenshots in `docs/images/` are export-ignored. Docs scripts removed (no `docker-compose.yml`). 0.3.0 in #53 |
| typo3-translation-validator | 0.3.0 | move-elevator/typo3-translation-validator#40, 0.3.0 in #80. RST docs in `Documentation/` and the docs scripts kept |
| xima-typo3-content-planner | 0.3.0 | xima-media/xima-typo3-content-planner#540, 0.3.0 in #568. First translation check there, `pagetreeFacets.*` suppressed as runtime-built keys. RST docs and the docs scripts kept |
| typo3-blueprints | 0.3.0 | konradmichalik/typo3-blueprints#64. Private, so `coveralls` only when public and the scorecard workflow fails until the repository is public. CGL on PHP 8.2. Optional Content Blocks, EXT:scheduler and EXT:dashboard stay dev dependencies with exceptions in the dependency analyser. `state` kept at `alpha`. Own unit test bootstrap kept. 22 findings of preset 0.7 in the baseline (8 direct time calls, 2 `json_decode()` without `JSON_THROW_ON_ERROR`, 9 closures importing by reference, 2 assertions behind such a closure). Rector's generated exception codes were out of range and replaced by hand |

## Inventory of 2026-12-04

Facts collected from fresh clones of all 23 repositories, plus a dry-run adoption: `copier copy --overwrite` with answers derived from `composer.json` and `ext_emconf.php` into a scratch copy of every repository not adopted yet, counting the project lines the template replaces.

Patterns across the repositories and what was decided:

| Pattern | Repositories | Decision |
|---------|--------------|----------|
| README and CONTRIBUTING overwritten on adoption | all | Template 0.2.0: created once, then project text |
| pcov as coverage driver | 20 of 23 | Template 0.2.0: default for new extensions, Xdebug documented as fallback |
| `GeneralUtilityMakeInstanceToConstructorPropertyRector` skipped for tests | 6, plus request-profiler during adoption | Template 0.2.0 |
| `Documentation-GENERATED-temp/`, `tailor-version-artefact/` ignored | 14 and 7 | Template 0.2.0 |
| Workflow inputs (`php-version`, `coveralls`, `exclude`, `databases`, `vendor-bundling`) | 2 to 6 each | Kept per project, listed in `AGENTS.md` |
| Lock resolved for PHP 8.4 | pagetree-facets, pulse, toolbox | Kept per project, see `AGENTS.md` |
| `NullToStrictStringFuncCallArgRector` skipped | 9 | Open |
| RST docs in `Documentation/` with `docs` scripts | 6 and 7 | Open: template option once one of them is adopted |
| `eliashaeussler/typo3-vendor-bundler` | 6 | Open: template option once one of them is adopted |
| TYPO3 12 | image-compression, login-warning | Out of scope |
| `config.audit.block-insecure: false` | 7 | Removed on adoption, locked advisories are fixed by updating `typo3/*` |
| `.test/` in `.gitignore` | 7 | Unverified leftover of an older DDEV add-on layout, check on adoption |
| Generated or byte-exact files hit by the repository-wide EditorConfig lint (vendor bundles, mbox fixtures, recorded HTTP responses) | letterbox, outbound | Exempted per project in `.editorconfig`. Open: exempt `Resources/Private/Libs/` in the template together with a vendor bundling option |

## Adoption notes

Project lines replaced in the dry run with template 0.1.4 → 0.2.0, and what an adoption has to keep or decide. A dash in the first column means Copier refused the answers.

| Repository | Lines replaced | Blockers and deviations |
|------------|----------------|-------------------------|
| typo3-ai-mate | 361 → 208 | – |
| typo3-dump-server | – | **Blocker:** TYPO3 11 and 12. Move `Documentation/` to `docs/`, vendor bundling, `block-insecure: false` |
| typo3-environment-indicator | 417 → 251 | RST docs, vendor bundling, `block-insecure: false` |
| typo3-image-compression | – | **Blocker:** TYPO3 12, stays outside. `block-insecure: false` |
| typo3-letter-avatar | 249 → 175 | move `Documentation/` to `docs/`, vendor bundling, `block-insecure: false`, no pcov, Rector level 14 |
| typo3-login-warning | – | **Blocker:** TYPO3 12, stays outside. Move `Documentation/` to `docs/`, CGL on PHP 8.3, `block-insecure: false` |
| typo3-mcp-server-content-planner | 343 → 259 | no `composer.lock`, PHPStan level 6 |
| typo3-page-metrics | 454 → 323 | `coveralls: false`, no `AGENTS.md` |
| typo3-toolbox | – | **Blocker:** no `ext_emconf.php` and no `authors`, so the answers cannot be derived. JavaScript tooling, lock and CGL on PHP 8.4, no pcov, Rector level 14, no `AGENTS.md` |
| typo3-translation-validator | – | **Blocker:** category `cli` is not among the template's choices. RST docs, `coveralls: false`, `block-insecure: false`, no `AGENTS.md` |
| xima-typo3-content-planner | 297 → 218 | RST docs, JavaScript tooling, PHPStan level not set |
| xima-typo3-frontend-edit | 270 → 180 | RST docs |

## Wave 1: close to the standard

| Repository | TYPO3 | Level | Gaps |
|------------|-------|-------|------|
| typo3-dump-server | `^11.5 \|\| … \|\| ^14.0` | max | security.yml trigger, pins, providesPackages. Supports TYPO3 11 and 12, which the template's `typo3_constraint` validator rejects: adopt by hand or keep outside Copier |
| typo3-ai-mate | `^13.4 \|\| ^14.3` | max | pins, `ttt-phpstan` (archived, use the rule from ttt), baseline 22 |
| typo3-environment-indicator | `^13.4.23 \|\| ^14.3` | 8 | security.yml trigger, pins, ttt rule, baseline 44. RST docs in `Documentation/` (keep) |

## Wave 2: tooling behind

| Repository | TYPO3 | Level | Gaps |
|------------|-------|-------|------|
| typo3-letter-avatar | `^13.4 \|\| ^14.0` | 8 | Pins, PHP 8.6 in matrix, `failOnWarning`/`failOnRisky`, `composer-require-checker.json`, dead code, ttt rule, providesPackages, baseline 86 |
| typo3-translation-validator (private) | `^13.4 \|\| ^14.3` | 8 | Triggers, no `security.yml`, pins, PHP 8.6, PHPUnit strictness, `composer-require-checker.json`, no `AGENTS.md`, dead code, no ttt, preset 0.4, CGL lock |

## Wave 3: larger gaps

| Repository | TYPO3 | Level | Gaps |
|------------|-------|-------|------|
| typo3-page-metrics | `^13.4 \|\| ^14.0` | 8 | Own test workflow instead of `tests-typo3`, triggers, pins 0.1.0, PHP 8.6, PHPUnit strictness, no `AGENTS.md`, dead code, ttt 0.4, preset 0.4, CGL lock, functional tests not in `composer test` |
| typo3-mcp-server-content-planner | `^13.4 \|\| ^14.3` | 6 | Level 6, triggers, pins 0.1.0, PHP 8.6, PHPUnit strictness, dead code, no ttt, preset 0.6, CGL lock, providesPackages |

## Outside the template scope

The template targets `konradmichalik/typo3-*`. These extensions belong to other vendors and use the same tooling, so the findings are listed for reference. Adopting them needs `vendor`, `php_namespace`, `author_*` and the CODEOWNERS answers changed.

| Repository | TYPO3 | Level | Gaps |
|------------|-------|-------|------|
| move-elevator/typo3-image-compression | `^12.4 \|\| ^13.4 \|\| ^14.3` | 8 | TYPO3 12 (outside the validator), triggers, pins, PHP 8.6 in matrix, PHPUnit strictness, `FunctionalTests.xml`, `composer-require-checker.json`, providesPackages, baseline 67 |
| move-elevator/typo3-login-warning | `^12.0 \|\| ^13.0 \|\| ^14.3` | 8 | TYPO3 12, triggers, pins, PHP 8.6 in matrix, PHPUnit strictness, root dependency configs, providesPackages. Branch protection requires `cgl / cgl` on pull requests |
| move-elevator/typo3-pulse | `^13.4 \|\| ^14.3` | 8 | Not adopted on purpose. Pins 0.0.1, triggers, PHP 8.6, PHPUnit strictness, no `AGENTS.md`, dead code, no ttt, preset 0.3, CGL lock, providesPackages |
| move-elevator/typo3-toolbox | `^14.3` | 8 | Own test workflow, pins 0.1.0, no `security.yml`, PHP `^8.4`, no `AGENTS.md`, no ttt, CGL lock, providesPackages |
| xima-media/xima-typo3-content-planner | `^13.4 \|\| ^14.3` | ? | `tests.yml` pinned to an untagged `main` commit, PHPStan level not set in `phpstan.neon`, baseline 230, PHPUnit strictness, `composer-require-checker.json`, no ttt, providesPackages |
| xima-media/xima-typo3-frontend-edit | `^13.4 \|\| ^14.0` | 8 | Pins, PHPUnit strictness, `composer-require-checker.json`, ttt 0.8 and rule, preset 0.6, providesPackages |

## Archived

typo3-heatmap, typo3-natural-language-query, typo3-todo-list, typo3-eval-additions and typo3-bot-inspect are archived on GitHub and out of scope.
