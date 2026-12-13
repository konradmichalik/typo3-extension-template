# Instructions for AI agents

You are aligning a TYPO3 extension repository with this template. The standard is defined by `template/` (the files) and `CONVENTIONS.md` (the rules and reasons). Read both before changing anything.

## Preferred path: Copier

If `copier` is available:

1. Create a branch `chore/adopt-template`.
2. Run `copier copy --overwrite git@github.com:konradmichalik/typo3-extension-template.git .` and answer the questions from the existing `composer.json` and `ext_emconf.php` (extension key, vendor, namespace, title, description, category, the `typo3/cms-core` constraint as is, lowest PHP version, functional tests present, TypoScript present, TER release workflow present, icon file, first copyright year from existing file headers).
3. Review `git diff` file by file and restore project-specific content (see below).
4. Run `ddev composer cgl fix`, `ddev composer cgl lint`, `ddev composer cgl sca`, `ddev composer cgl analyze`, `ddev composer cgl migration:rector -- --dry-run`, `ddev composer test`.
5. Commit with `chore: adopt typo3-extension-template`.

## Update an adopted extension

For a repository with `.copier-answers.yml`:

1. Create a branch `chore/template-<version>`.
2. Run `copier update --vcs-ref <tag> --defaults --skip-answered`. Conflicts appear as merge markers: keep the project-specific side (see below) and take the template side for everything else. `copier update` also deletes files the template dropped; move their exceptions first.
3. Continue with "Afterwards" below, then run the checks from step 4 above.
4. Commit with `chore: update to typo3-extension-template <version>`.

`_src_path` in `.copier-answers.yml` must be the Git URL, not a local path, otherwise `copier update` only works on the machine that ran `copier copy`.

## Fallback: manual alignment

If Copier is not available, render each file in `template/` by hand: replace `[[ variable ]]` with the value from the answers above, evaluate `[% if … %]` blocks, drop the `.jinja` suffix. Leave `.copier-answers.yml` out; the maintainer creates it later with `copier copy`.

## What to keep from the existing repository

* Additional `require`/`require-dev` entries and `autoload-dev` namespaces in `composer.json`
* Project-specific exceptions in `Tests/CGL/phpstan.neon` (below the marker line, with their comments) and the existing `phpstan-baseline.neon`
* Exceptions in `Tests/CGL/composer-dependency-analyser.php`
* `AGENTS.md` and `CLAUDE.md` (Copier keeps existing ones). Add the shared sections of `template/AGENTS.md.jinja` that are missing. If the instructions live in `CLAUDE.md`, move them into `AGENTS.md` and reduce `CLAUDE.md` to `@AGENTS.md`
* `extra.typo3/cms.version` in `composer.json`: set it to the current release, not `0.1.0`
* A higher PHPStan level (`max`)
* `README.md` and `CONTRIBUTING.md`: Copier keeps existing ones. Align them by hand with the rendered template (render it into a scratch directory with the same answers): README header and badge row, requirements, motivation as plain prose instead of a `> [!NOTE]`, the fixed section order from CONVENTIONS.md; the shared CONTRIBUTING sections and commands. Keep extra sections that document real project workflows (e.g. benchmarks)
* Extra DDEV services (`.ddev/docker-compose.<name>.yaml`)
* The existing extension icon (set `icon_file` accordingly)
* `Classes/Compatibility/` and its version checks (see CONVENTIONS.md)
* Custom test bootstraps referenced from `phpunit.xml`
* Extra jobs in workflow files (e.g. a JavaScript job next to the reusable test workflow) and project inputs of the reusable workflows: `php-version` in `cgl.yml`, `coveralls`, `exclude` and `databases` in `tests.yml`, `vendor-bundling` in `release.yml`
* A lock resolved for a higher PHP version than the lowest supported one (e.g. PHP 8.4 because DDEV runs 8.4): drop `config.platform.php` in `composer.json` instead of re-resolving the whole lock, and keep the matching `php-version` in `cgl.yml` (see typo3-pagetree-facets)
* `keywords` and other extra metadata in `composer.json`

## What to remove

* Root-level `php-cs-fixer.php`, `phpstan.neon`, `phpstan-baseline.neon`, `rector.php` (move rule exceptions into `Tests/CGL/`)
* `composer-require-checker.json` and `composer-unused.php` (replaced by `Tests/CGL/composer-dependency-analyser.php`; move their exceptions there, each with a comment)
* `konradmichalik/ttt-phpstan` (archived, the rule ships with `konradmichalik/ttt` 0.8+)
* `FunctionalTests.xml` (replaced by `phpunit.functional.xml`)
* `LICENSE` (replaced by `LICENSE.md`)
* `Documentation/` with Markdown or only images: move to `docs/`. Restructuring existing `docs/` onto the chapter catalog is a separate step with the repo-docs skill in Migrate mode, not part of the adoption. `Documentation/` with RST (`Index.rst`, `guides.xml`) is official documentation: keep it
* Composer scripts in `Tests/CGL/composer.json` that reference undefined scripts

## Afterwards

* After `copier copy --overwrite`, delete the placeholders Copier created next to existing content: `.gitkeep` in `Classes/`, `Tests/Unit/`, `Tests/Functional/` and `docs/images/`, the example tests and `docs/configuration.md`. From template 0.1.3 on, `copier update` no longer creates them
* The DDEV add-on seeds `Tests/Acceptance/Fixtures/` once and then only reads it, so the project maintains these files. Template 0.1.4 exempts them from EditorConfig to keep the seeded files comparable with the add-on's; whitespace that `cgl fix:editorconfig` changed there under 0.1.2 or 0.1.3 can stay or be restored with `git checkout <ref> -- <file>`
* From template 0.2.1 on, members that only tests call count as dead code. An update can report them: mark real public API with `@api`, otherwise remove the member or add it to the baseline as follow-up
* From template 0.2.3 on, `Tests/CGL` requires Rector 2.9.3 and PHPStan 2.4. Drop older Rector caps (such as `~2.8.3` or `>=2.8.3 <2.9`) and PHPStan pins (such as `~2.3.7`), then update both in one step: `ddev composer -d Tests/CGL update --with-all-dependencies rector/rector phpstan/phpstan ssch/typo3-rector`
* Delete leftover root caches (`.php-cs-fixer.cache`, `.phpunit.result.cache`, `.phpunit.cache/`). The template writes them to `Tests/CGL/` and `.Build/` and no longer ignores them in the root
* Raised constraints make the root `composer.lock` outdated. If the locked versions still satisfy them, `ddev composer update --lock` only refreshes the hash; an update with all dependencies would pull in unrelated majors (typo3-routing: guzzle 7 to 8). Otherwise update the changed packages with `ddev composer update --with-all-dependencies <packages>`. If Composer refuses locked TYPO3 versions because of security advisories, add `"typo3/*"` to the update instead of ignoring the advisories
* Since template 0.1.2 the EditorConfig lint checks the whole repository instead of `Tests/CGL/`. `ddev composer cgl fix:editorconfig` fixes what it finds in existing files, review that diff like any other
* Run the tests right after `ddev composer cgl fix`. php-cs-fixer-preset 0.4 turns `assertEquals` into `assertSame` (`php_unit_strict`), which breaks tests that compare different instances by value. Then turn the rule off in `Tests/CGL/.php-cs-fixer.php` with a comment instead of rewriting the tests (see typo3-outbound, typo3-letterbox)
* With two supported majors, CI runs PHPStan a second time against the lowest one (`sca-typo3-version`). Code behind a version check that uses APIs of the newer major fails there. Add `Tests/CGL/phpstan.typo3-<major>.neon` that includes `phpstan.neon` and holds scoped ignores with a reason, a script `sca:php:typo3-<major>` (`@sca:php --configuration=phpstan.typo3-<major>.neon`) and `sca-typo3-script` in `cgl.yml` (see typo3-pagetree-facets, typo3-letterbox). A class that implements an interface missing in that major cannot be ignored, exclude it with `excludePaths`. Check it locally with `ddev composer update --with="typo3/cms-core:^<floor>"`, then restore `composer.lock`
* `phpunit.xml` now sets `failOnWarning` and `failOnRisky`. If existing tests start failing because of that, fix the tests or report it; do not remove the flags silently
* Dead code detection, the ttt rule and newer preset versions report findings in existing code. Fix them, mark public API with `@api`, or add a scoped ignore with a reason. Only findings in existing code may go into the baseline; list the larger groups (exception codes, time calls) as follow-up in the PR
* Add `../../ext_localconf.php` to `paths` in `Tests/CGL/phpstan.neon` if the file exists
* Commit the `Tests/CGL/composer.lock` that `ddev composer install` creates
* Functional tests now default to SQLite and run in `composer test`. If a suite depends on MySQL behaviour, set `typo3DatabaseDriver` accordingly and note it in CONTRIBUTING.md

## Do not

* Change PHP code in `Classes/` as part of the adoption
* Raise or lower TYPO3/PHP support; take the current lowest versions
* Edit files owned by the DDEV add-on
* Invent README sections outside the order in `CONVENTIONS.md`

Verify every claim against the repository; do not rely on general TYPO3 knowledge for project specifics.
