# Instructions for AI agents

You are aligning a TYPO3 extension repository with this template. The standard is defined by `template/` (the files) and `CONVENTIONS.md` (the rules and reasons). Read both before changing anything.

## Preferred path: Copier

If `copier` is available:

1. Create a branch `chore/adopt-template`.
2. Run `copier copy --overwrite <template> .` and answer the questions from the existing `composer.json` and `ext_emconf.php` (extension key, vendor, namespace, title, description, category, the `typo3/cms-core` constraint as is, lowest PHP version, functional tests present, TypoScript present, TER release workflow present, icon file, first copyright year from existing file headers).
3. Review `git diff` file by file and restore project-specific content (see below).
4. Run `ddev composer cgl fix`, `ddev composer cgl lint`, `ddev composer cgl sca`, `ddev composer cgl analyze`, `ddev composer cgl migration:rector -- --dry-run`, `ddev composer test`.
5. Commit with `chore: adopt typo3-extension-template`.

## Fallback: manual alignment

If Copier is not available, render each file in `template/` by hand: replace `[[ variable ]]` with the value from the answers above, evaluate `[% if … %]` blocks, drop the `.jinja` suffix. Leave `.copier-answers.yml` out; the maintainer creates it later with `copier copy`.

## What to keep from the existing repository

* Additional `require`/`require-dev` entries and `autoload-dev` namespaces in `composer.json`
* Project-specific exceptions in `Tests/CGL/phpstan.neon` (below the marker line, with their comments) and the existing `phpstan-baseline.neon`
* Exceptions in `Tests/CGL/composer-dependency-analyser.php`
* `AGENTS.md` and `CLAUDE.md` (Copier keeps existing ones). Add the shared sections of `template/AGENTS.md.jinja` that are missing. If the instructions live in `CLAUDE.md`, move them into `AGENTS.md` and reduce `CLAUDE.md` to `@AGENTS.md`
* `extra.typo3/cms.version` in `composer.json`: set it to the current release, not `0.1.0`
* A higher PHPStan level (`max`)
* README content inside the fixed section order: description, screenshot, NOTE, features, quick start, optional topic sections, credits
* Extra CONTRIBUTING sections that document real project workflows (e.g. benchmarks)
* Extra DDEV services (`.ddev/docker-compose.<name>.yaml`)
* The existing extension icon (set `icon_file` accordingly)
* `Classes/Compatibility/` and its version checks (see CONVENTIONS.md)
* Custom test bootstraps referenced from `phpunit.xml`
* Extra jobs in workflow files (e.g. a JavaScript job next to the reusable test workflow)
* `keywords` and other extra metadata in `composer.json`

## What to remove

* Root-level `php-cs-fixer.php`, `phpstan.neon`, `phpstan-baseline.neon`, `rector.php` (move rule exceptions into `Tests/CGL/`)
* `composer-require-checker.json` and `composer-unused.php` (replaced by `Tests/CGL/composer-dependency-analyser.php`; move their exceptions there, each with a comment)
* `konradmichalik/ttt-phpstan` (archived, the rule ships with `konradmichalik/ttt` 0.8+)
* `FunctionalTests.xml` (replaced by `phpunit.functional.xml`)
* `LICENSE` (replaced by `LICENSE.md`)
* `Documentation/` with Markdown or only images: move to `docs/` (lowercase kebab-case file names, images to `docs/images/`, fix all links). `Documentation/` with RST (`Index.rst`, `guides.xml`) is official documentation: keep it
* Composer scripts in `Tests/CGL/composer.json` that reference undefined scripts

## Afterwards

* Delete `.gitkeep` files Copier created in directories that already have content (`Classes/`, `Tests/Unit/`, `Tests/Functional/`)
* `phpunit.xml` now sets `failOnWarning` and `failOnRisky`. If existing tests start failing because of that, fix the tests or report it; do not remove the flags silently
* Dead code detection and the ttt rule report findings in existing code. Fix them, mark public API with `@api`, or add a scoped ignore with a reason. Only findings in existing code may go into the baseline
* Add `../../ext_localconf.php` to `paths` in `Tests/CGL/phpstan.neon` if the file exists
* Commit the `Tests/CGL/composer.lock` that `ddev composer install` creates
* Functional tests now default to SQLite and run in `composer test`. If a suite depends on MySQL behaviour, set `typo3DatabaseDriver` accordingly and note it in CONTRIBUTING.md

## Do not

* Change PHP code in `Classes/` as part of the adoption
* Raise or lower TYPO3/PHP support; take the current lowest versions
* Edit files owned by the DDEV add-on
* Invent README sections outside the order in `CONVENTIONS.md`

Verify every claim against the repository; do not rely on general TYPO3 knowledge for project specifics.
