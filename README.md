<div align="center">

![icon](icon.png)

# `typo3-extension-template`

</div>

Private [Copier](https://copier.readthedocs.io/) template that defines the shared setup, tooling and documentation layout of all `konradmichalik/typo3-*` extensions.

Kept separately in each repository, the shared setup drifts. The template is the single source of truth: the files in [`template/`](template/) are the standard, rendered from a handful of answers per extension, and [`CONVENTIONS.md`](CONVENTIONS.md) explains *what* the standard is and *why*. The answers live in `.copier-answers.yml` of each extension, so `copier update` carries every template change into it as a reviewable diff.

> [!IMPORTANT]
> Personal development template, built for my own extensions and not meant for general use. Expect breaking changes without notice.

## ✨ Features

- **Derived configuration**: constraints, CI matrix, Rector level and README requirements follow from a handful of answers
- **Isolated QA tooling**: PHP CS Fixer, PHPStan with dead code detection, Rector and the dependency analyser in `Tests/CGL/`, with a committed lock file
- **Translation checks**: unused and missing keys and XLIFF structure, checked in CI with `typo3-translation-validator`
- **Pinned CI**: workflows call `konradmichalik/reusable-github-actions` by commit SHA
- **Local TYPO3 instances**: DDEV with the `konradmichalik/ddev-typo3-multi-version-extension` add-on
- **Documentation layout**: README section order, `docs/` index and `AGENTS.md` for coding agents

## 🔥 Installation

### Requirements

* Copier ≥ 9.6 (`pipx install copier` or `brew install copier`)
* Access to this private repository (SSH)

## 🚀 Quick start

```bash
copier copy git@github.com:konradmichalik/typo3-extension-template.git typo3-my-extension
cd typo3-my-extension
git init -b main
ddev config --auto --php-version=8.2 --webimage-extra-packages=php8.2-pcov
ddev add-on get konradmichalik/ddev-typo3-multi-version-extension
ddev start && ddev composer install
```

The new extension passes lint, static analysis and its placeholder tests from the first commit.

## ⚡ Usage

### Adopt an existing extension

```bash
cd typo3-existing-extension
git switch -c chore/adopt-template
copier copy --overwrite git@github.com:konradmichalik/typo3-extension-template.git .
git diff
```

Copier overwrites every template-managed file. Review the diff and restore project-specific content (extra `require` entries, PHPStan exceptions) and align README and CONTRIBUTING with the rendered template by hand. Files under `Classes/`, `Configuration/`, `Resources/`, `docs/` and `Tests/{Unit,Functional}`, the PHPStan baseline, `README.md`, `CONTRIBUTING.md`, `AGENTS.md` and `CLAUDE.md` are only created if missing, so their content stays the project's.

For AI agents doing this: see [`AGENTS.md`](AGENTS.md).

### Update an extension

```bash
copier update
```

Copier renders the old and the new template version and applies the difference as a 3-way merge. Local additions survive; conflicts appear as regular merge markers.

## ⚙️ Configuration

| Question | Default | Effect |
|----------|---------|--------|
| `extension_key` | – | Everything derives from it |
| `repository_name` | key with dashes | Badges, links |
| `vendor` | `konradmichalik` | Composer, CODEOWNERS, issue assignee |
| `composer_name` | `vendor/repository_name` | Composer package name, Packagist badges, `composer require` |
| `php_namespace` | `KonradMichalik\PascalKey` | Autoload |
| `title`, `description` | – | README, composer.json, ext_emconf.php |
| `category` | `be` | ext_emconf.php |
| `author_name`, `author_email` | Konrad Michalik | File headers, composer.json, ext_emconf.php |
| `copyright_year` | 2026 | File headers |
| `icon_file` | `Extension.svg` | README header |
| `typo3_constraint` | `^13.4 \|\| ^14.3` | Composer and emconf constraints, CI matrix (the LTS minor of each major, also for `^14.0`), second SCA run, Rector level, README requirements |
| `php_min` | `8.2` | Constraints, CI matrix, Rector level, CGL platform (max is always 8.6) |
| `functional_tests` | yes | `phpunit.functional.xml`, testing-framework, phpcov, functional tests in `composer test` and merged coverage |
| `typoscript` | no | TypoScript lint, locally and in CI |
| `ter_publish` | yes | Release workflow, TER badges |

Other vendors need `vendor`, `php_namespace` and the author answers changed. `composer_name` and CODEOWNERS follow `vendor`.

## 🧑‍💻 Contributing

Every change to `template/` gets a tag (`x.y.z`). `copier update` always moves to the latest tag. Before tagging, refresh the tool versions and the reusable-github-actions pins, they are what new extensions start with. The smoke workflow renders both variants and runs lint, SCA, dependency analysis, Rector and the tests on every push to `main` and every pull request.

The adoption state of every extension is tracked in [`ROLLOUT.md`](ROLLOUT.md).

## ⭐ License

The template repository is private. Extensions generated from it are licensed under GPL-2.0-or-later, see [`template/LICENSE.md`](template/LICENSE.md).
