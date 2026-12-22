# Conventions for konradmichalik TYPO3 extensions

This document describes the standard that `template/` implements. When the template and this document disagree, the template wins and this document gets fixed.

## Scope

Applies to every public TYPO3 extension under `konradmichalik/typo3-*`. Forks and third-party packages are out of scope.

## License

`GPL-2.0-or-later`, file `LICENSE.md`. TYPO3 core is GPL-2.0-or-later, so extensions stay on that license (unlike standalone PHP libraries, which use GPL-3.0-or-later).

## Repository layout

```
.github/            workflows + issue templates (template-managed)
Classes/            PSR-4 root
Configuration/      Services.yaml, TCA, Backend, …
Resources/          Private (Language, Templates), Public (Icons, CSS, JS)
Tests/CGL/          isolated Composer project with all code-quality tools
Tests/Unit/         unit tests
Tests/Functional/   functional tests (optional)
docs/               Markdown documentation (see below)
.ddev/              managed by the DDEV add-on, never by the template
```

Root files: `composer.json`, `ext_emconf.php`, `phpunit.xml`, `phpunit.functional.xml` (optional), `packaging_exclude.php`, `renovate.json`, `version-bumper.yaml`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CODEOWNERS`, `LICENSE.md`, `AGENTS.md`, `CLAUDE.md`, `.editorconfig`, `.gitattributes`, `.gitignore`, `.copier-answers.yml`.

Not allowed in the root: `php-cs-fixer.php`, `phpstan.neon`, `rector.php`, `FunctionalTests.xml`, `composer-require-checker.json`, `composer-unused.php`. Their job is done by `Tests/CGL/` and `phpunit.functional.xml`.

`AGENTS.md` is the single source of agent instructions, `CLAUDE.md` only contains `@AGENTS.md`. The template creates `AGENTS.md` once with the shared tooling rules; the project overview and structure are filled in per extension, and `copier update` never touches it again.

## Code quality

All tools live in `Tests/CGL/composer.json` and are called through `composer cgl <script>` (locally `ddev composer cgl <script>`). The script names are fixed:

| Group | Scripts |
|-------|---------|
| `lint` | `lint:composer`, `lint:editorconfig`, `lint:language`, `lint:php`, `lint:typoscript` (only with TypoScript) |
| `fix` | `fix:composer`, `fix:editorconfig`, `fix:php` |
| `sca` | `sca:php` (PHPStan level 8 via `konradmichalik/phpstan-typo3-preset`, with dead code detection and the ttt rule) |
| `analyze` | `analyze:dependencies` (shipmonk/composer-dependency-analyser) |
| `migration` | `migration:rector` |

Translations are also checked by `composer lint:translations`, a root script and not a CGL one: `translations:validate` and `translations:orphans` of `move-elevator/typo3-translation-validator` boot TYPO3, which the CGL project cannot (`replace: typo3/cms-core`). The validator is not listed in `composer.json`, the `translations` workflow installs it at run time, which keeps it out of the test matrix. Suppressions live in `Configuration/TranslationValidator.yaml`, each with a comment. A legacy backlog of orphans and missing references goes into a baseline (`--generate-baseline`, then add `--baseline` to `lint:translations:orphans`), new code never does. `translations:validate` has no baseline, fix its errors. `lint:language` stays until the new job has run in a few extensions.

`Tests/CGL/composer-dependency-analyser.php` is the only dependency check (`shipmonk/composer-dependency-analyser`, called through `composer cgl analyze`). Exceptions there get a comment. While `Classes/` holds no PHP file yet, the config ignores the unused `typo3/cms-core`; the analyser fails on ignores that never match, so the exception switches itself off with the first class.

`Tests/CGL/composer.lock` is committed, with `config.platform.php` set to the lowest supported PHP version. Tool releases reach CI only through a Renovate PR, not through a fresh resolve on the next run. `rector/rector` 2.9 needs `ssch/typo3-rector` 3.18 or newer, which ships its own copy of `MethodCallToStaticCall` (removed in Rector 2.9). `rector/rector` and `phpstan/phpstan` move together, since Rector releases require a matching PHPStan version; Renovate updates them in one group.

The CGL workflow runs `analyze`, `lint:composer`, `lint:editorconfig`, `lint:php`, `sca:php` and `migration:rector --dry-run`, plus `lint:language` (and `lint:typoscript` with TypoScript) through `extra-lint-scripts`. With two supported majors, `sca-typo3-version` runs PHPStan a second time against the lowest major; the `cgl` job analyses the locked (highest) one. Code that uses APIs of the newer major behind a version check gets `Tests/CGL/phpstan.typo3-<major>.neon` with scoped ignores and its own script, passed as `sca-typo3-script` (see `AGENTS.md`).

Every script listed in a group must be defined. `CONTRIBUTING.md` lists exactly the scripts that exist. A linter package is only required together with its script (`helmich/typo3-typoscript-lint` only with TypoScript).

### PHPStan

* Level 8 for every extension. `max` is allowed where an extension already reaches it; do not lower it
* `phpstan.neon` includes the preset, `phpstan/phpstan-phpunit`, `shipmonk/dead-code-detector`, `konradmichalik/phpstan-typo3-dead-code` and the ttt extension from the root `vendor/` (ttt is a root dev dependency, so the CGL project does not need it and avoids its `typo3/cms-core` conflict)
* `sca:php` passes `--autoload-file=../../vendor/autoload.php`, otherwise the dead code detector does not recognise overrides of project dependencies
* The dead code detector's tests usage excluder is on (`devPaths: ../../Tests`): a member that only tests call counts as dead. ShipMonk ships it switched off
* `../../Configuration` stays in `paths` (route targets, TCA callbacks, TypoScript `userFunc`). Add `../../ext_localconf.php` once the extension has one
* Public API that nothing in the repository calls gets `@api`. `shipmonkDeadCode.detect.deadProperties.neverRead` stays on; value objects read by Fluid or serialisation get a scoped ignore
* Exceptions go below the marked line in `phpstan.neon`, each scoped by identifier and path, each with a comment explaining why. This includes overriding a preset limit such as `cognitive_complexity`
* The baseline is for existing code only: when adopting the template or a new preset version. New code never goes into the baseline. Shrink it whenever code around an entry changes

## Tests

Root `composer.json` scripts: `test`, `test:unit`, `test:coverage`, plus `test:functional` when functional tests exist. `konradmichalik/ttt` is registered as PHPUnit extension in `phpunit.xml`; tests set global state through its attributes, never by hand. Both PHPUnit configs set `failOnWarning` and `failOnRisky`; functional tests default to SQLite (`typo3DatabaseDriver=pdo_sqlite`, overridable via environment), so they run locally and in CI without a database service.

The reusable test workflow calls exactly two scripts: `composer test` in the matrix and `composer test:coverage` for Coveralls. It starts MySQL for that purpose. So with functional tests, `test` runs unit **and** functional tests, and `test:coverage` merges both via `phpunit/phpcov` into `.Build/coverage/clover.xml`. A functional suite that is not part of these two scripts never runs in CI.

## CI

Workflows only call `konradmichalik/reusable-github-actions`, pinned to a commit SHA with the version as comment. Pin bumps happen in the template, then roll out via `copier update`. Workflow files: `cgl.yml`, `tests.yml`, `translations.yml`, `security.yml`, `scorecard.yml`, `pr-labels.yml`, `release.yml` (only with TER publishing). Every caller starts from `permissions: {}` and grants per job.

`cgl.yml`, `tests.yml`, `translations.yml` and `security.yml` follow the caller trigger convention of reusable-github-actions: `push` on `main` and `renovate/**`, plus `pull_request`. Not `push` on `'**'`, which runs every pull request twice. `scorecard.yml` runs on `main`, weekly and on demand only.

The release notes are generated by GitHub and sorted by label. `pr-labels.yml` sets the label from the conventional commit type of the pull request title (`feat`, `fix`, `perf`, `docs`, `chore(deps)`, `build`, `ci`, `refactor`, `release`, `style`, `test` and `chore` as `chore`, the scope `security` and a `!` for breaking changes), `.github/release.yml` maps the labels to the categories. A title without a known type ends up in `Other changes`, so use the type on every pull request title.

## Versions

* PHP constraint in `composer.json`: tilde list (`~8.2.0 || ~8.3.0 || …`); in `ext_emconf.php`: range (`8.2.0-8.6.99`)
* TYPO3 constraint: caret ranges per major, patch floors allowed (`^13.4 || ^14.3.6`). `ext_emconf.php` takes the lowest floor and the highest major (`13.4.0-14.99.99`); it cannot express gaps between majors
* Dev-only core packages (`cms-base-distribution`, `cms-lowlevel`) use the floors without patch level (`^13.4 || ^14.3` for `^13.4 || ^14.3.6`)
* CI matrix: one entry per major, its LTS minor (13.4, 14.3), also when the floor is lower (`^14.0`). Each entry is installed as `^<entry>` next to the constraint, so the highest jobs reach the latest release and the lowest jobs the LTS or a higher patch floor. A sprint release below the LTS is accepted by the constraint but not tested
* PHP: every version from the lowest supported one up to 8.6
* Rector's TYPO3 level set is the **lowest** supported major. A higher level migrates code to APIs the lowest major does not have
* Constraints, CI matrix and Rector level change together, through the Copier answers

TYPO3 14.3 deprecates `ext_emconf.php` in favour of `version` and `providesPackages` in `composer.json` (`extra.typo3/cms`). The template generates both: TYPO3 13 and TER still read `ext_emconf.php`, TYPO3 14.3 reads `composer.json` and skips `ext_emconf.php` once both keys are present (`PackageManager::isComposerOnlyCapable()`), so functional tests run without the deprecation. The `typo3-extension` preset of version-bumper keeps both versions in sync on release. Drop `ext_emconf.php` once TYPO3 13 support ends.

### Renovate and the template

Renovate keeps bumping constraints and action SHAs in each extension. That does not fight the template: `copier update` only touches a line when the template itself changed it, so a newer version in the repo survives. Conflicts appear only when both sides bumped the same line; keep the higher version. The versions in the template matter for new extensions, so refresh them when tagging a template release.

## Supporting several TYPO3 majors

The regular namespace targets the **newest** supported major. Code that exists only because an older major lacks an API lives in `Classes/Compatibility/V<major>/`, named after the major that needs it (`V13`). Tests mirror it in `Tests/Unit/Compatibility/V<major>/`. PHP namespaces cannot start with a digit, hence the `V`.

Rules:

1. Use a compatibility class when a whole unit of behaviour differs (a middleware instead of an event listener, a different controller). A single differing call stays inline behind a version check.
2. The version check happens in exactly one place per feature: where the code is registered (`Configuration/RequestMiddlewares.php`, `Configuration/Services.php`, `ext_localconf.php`), not inside business logic. Shared logic stays outside `Compatibility/` and is used by both paths (see typo3-pagetree-facets: `TreeFilterResolver` behind `PageTreeFilterListener` and `Compatibility\V13\PageTreeFilterMiddleware`).
3. Compatibility classes depend only on APIs that exist in every supported major where possible. PHPStan runs against the highest dependencies only, so anything else needs scoped ignores.
4. A class that only type-hints a class missing in one major is harmless for the container (typo3-pagetree-facets' v14 listener on v13). A class that *extends or implements* a missing class or interface fails as soon as the container loads it. Such classes get excluded from the resource in `Services.yaml` and registered behind the version check in `Configuration/Services.php`.
5. Dropping a major means: delete `Classes/Compatibility/V<major>/`, its tests and the version check, then raise the constraint. `grep -rn "V<major>"` should come back empty.

`Compatibility/` is not part of the template; it appears only in extensions that need it.

## README

The template creates `README.md` and `CONTRIBUTING.md` once; afterwards they are project text and `copier update` leaves them alone. This section is the standard they are kept to.

Fixed section order. Optional sections are marked; no other H2 sections before *Documentation*. Emoji only on H2.

1. Centered header: icon, `# TYPO3 extension \`key\``, badge row
2. One-sentence description, optional screenshot from `docs/images/`, then the motivation as plain prose without a heading or admonition: two to four sentences on what was missing, why the obvious alternative falls short and what the extension does instead. Readers skip boxes and sections, not the first paragraph
3. `## ✨ Features`
4. `## 🔥 Installation` with `### Requirements`, optional `### Compatibility` (version table, only with more than one maintained major), `### Composer`, `### TER`, optional `### Setup`
5. `## 🚀 Quick start`: the shortest path to a visible result, nothing more
6. Optional topic sections only if `docs/` would be overkill, otherwise link to `docs/`: `## ⚡ Usage`, `## ⚙️ Configuration`, `## 📖 How it works` (only where the mechanism is not obvious), `## 🔗 Related` (sibling extensions)
7. `## 📚 Documentation`: the chapter table from `docs/README.md`
8. `## 🧑‍💻 Contributing`
9. Optional `## 💎 Credits`
10. `## ⭐ License`

Badge row, in this order: TER version, supported TYPO3 versions (typo3-badges), PHP (Packagist), Coverage, CGL, Tests, License. Without TER: Packagist version and the `typo3/cms-core` constraint from Packagist instead of the first two. Every badge reads the manifest or a registry, none is a hand-written version string. The TER section, and without TER the Composer section, carries only the downloads badge, the version is already in the header

## Documentation

The standard is the repo-docs skill in [`konradmichalik/claude-repo-docs`](https://github.com/konradmichalik/claude-repo-docs): three layers (README and `docs/` for users, `CONTRIBUTING.md` for contributors, `docs/.concepts/` for the maintainer), a fixed chapter catalog, page patterns, and `scripts/check-docs`, which CI runs. It is not repeated here, so the two cannot drift apart.

What the template ships for it:

* `docs/README.md` as index and `docs/configuration.md` as first chapter, `docs/images/` for images, also those of the README
* `/docs export-ignore` in `.gitattributes`, so `docs/` and its concepts never ship with the package
* `.github/pull_request_template.md` with the documentation checkbox
* The documentation rule in `CONTRIBUTING.md` and `AGENTS.md`: update affected docs in the same pull request

Official docs on docs.typo3.org (RST in `Documentation/`, as in typo3-environment-indicator) stay as they are; such an extension does not maintain `docs/` in parallel.

## DDEV

Provided by the add-on `konradmichalik/ddev-typo3-multi-version-extension`. Project-specific services go into `.ddev/docker-compose.<name>.yaml`; the add-on files are never edited by hand.

## Language

English for everything in the repository.
