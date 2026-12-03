# typo3-extension-template

Private [Copier](https://copier.readthedocs.io/) template that defines the shared setup, tooling and documentation layout of all `konradmichalik/typo3-*` extensions.

The template is the single source of truth. [`CONVENTIONS.md`](CONVENTIONS.md) explains *what* the standard is and *why*; the files in [`template/`](template/) are the standard.

## Requirements

* Copier ≥ 9.4 (`pipx install copier` or `brew install copier`)
* Access to this private repository (SSH)

## New extension

```bash
copier copy git@github.com:konradmichalik/typo3-extension-template.git typo3-my-extension
cd typo3-my-extension
git init -b main
ddev config --auto
ddev add-on get konradmichalik/ddev-typo3-multi-version-extension
ddev start && ddev composer install
```

## Adopt an existing extension

```bash
cd typo3-existing-extension
git switch -c chore/adopt-template
copier copy --overwrite git@github.com:konradmichalik/typo3-extension-template.git .
git diff
```

Copier overwrites every template-managed file. Review the diff and restore project-specific content (extra `require` entries, PHPStan exceptions, additional README sections, benchmark docs in CONTRIBUTING). Files under `Classes/`, `Configuration/`, `Resources/`, `docs/` and `Tests/{Unit,Functional}`, the PHPStan baseline and `AGENTS.md` are only created if missing.

For AI agents doing this: see [`AGENTS.md`](AGENTS.md).

## Update an extension

```bash
copier update
```

Copier renders the old and the new template version and applies the difference as a 3-way merge. Local additions survive; conflicts appear as regular merge markers.

## Release the template

Every change to `template/` gets a tag (`x.y.z`). `copier update` always moves to the latest tag. Before tagging, refresh the tool versions and the reusable-github-actions pins, they are what new extensions start with. The smoke workflow renders both variants and runs lint, SCA, dependency analysis, Rector and the tests on every push to `main` and every pull request.

## Questions

| Question | Default | Effect |
|----------|---------|--------|
| `extension_key` | – | Everything derives from it |
| `repository_name` | key with dashes | Badges, links |
| `vendor` | `konradmichalik` | Composer, CODEOWNERS, issue assignee |
| `php_namespace` | `KonradMichalik\PascalKey` | Autoload |
| `title`, `description` | – | README, composer.json, ext_emconf.php |
| `category` | `be` | ext_emconf.php |
| `copyright_year` | 2026 | File headers |
| `icon_file` | `Extension.svg` | README header |
| `typo3_constraint` | `^13.4 \|\| ^14.3` | Composer and emconf constraints, CI matrix, second SCA run, Rector level, README requirements |
| `php_min` | `8.2` | Constraints, CI matrix, Rector level, CGL platform (max is always 8.6) |
| `functional_tests` | yes | `phpunit.functional.xml`, testing-framework, phpcov, functional tests in `composer test` and merged coverage |
| `typoscript` | no | TypoScript lint, locally and in CI |
| `ter_publish` | yes | Release workflow, TER badges |
