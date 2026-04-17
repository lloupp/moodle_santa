# Copilot Instructions for this repository

## Build, test, and lint commands

Use `server/moodle/` as the working directory for app code tasks.

```bash
# Frontend build/lint
grunt                 # startup pipeline (js + css + gherkin lint for current scope)
grunt js              # AMD/YUI JavaScript build (includes eslint:amd and eslint:yui)
grunt css             # SCSS/CSS lint + build tasks
grunt eslint          # JavaScript lint
grunt stylelint       # CSS/SCSS lint
grunt gherkinlint     # Behat .feature lint

# PHPUnit setup + test
php admin/tool/phpunit/cli/util.php
vendor/bin/phpunit

# Single test file
vendor/bin/phpunit mod/assign/tests/some_test.php

# Single test method
vendor/bin/phpunit --filter test_some_behavior mod/assign/tests/some_test.php

# Single testsuite (suite names are in phpunit.xml.dist)
vendor/bin/phpunit --testsuite core_testsuite
```

From repository root, use the packaged Windows runtime helpers for smoke testing:

```text
Start Moodle.exe  -> start services and open Moodle at http://localhost/
Stop Moodle.exe   -> stop bundled Apache/MariaDB
executa_cron.bat  -> run Moodle cron via bundled PHP
```

## High-level architecture

This repository is a Windows distribution wrapper around Moodle:

- `server/moodle/` is the actual Moodle application source (core + plugin-style subsystems such as `mod/`, `blocks/`, `auth/`, `local/`, `theme/`, etc.).
- `server/moodledata/` is runtime state/content storage, not source code.
- `server/apache/`, `server/mysql/`, and `server/php/` are bundled runtime binaries/config.
- `Start Moodle.exe`/`Stop Moodle.exe` orchestrate the bundled stack; `server/install/install.php` rewrites paths for relocatable XAMPP-style installs.
- `server/moodle/config.php` ties the app to the local bundle (`wwwroot`, DB on localhost, and Windows `dataroot` path).

Frontend build behavior is context-aware: Grunt detects the current component directory and scopes JS/CSS/Gherkin work to that component when possible, instead of always rebuilding the entire tree.

## Key conventions for this codebase

- Keep application logic changes inside `server/moodle/`; do not modify bundled infra binaries/config under `server/apache`, `server/mysql`, or `server/php` unless explicitly required.
- Treat `server/moodledata/` as environment/runtime data; avoid committing edits there.
- Moodle frontend convention: edit JS in `amd/src/*.js`; build outputs are generated into `amd/build/*.min.js` via Grunt/Rollup.
- Theme styling convention: theme SCSS lives under `theme/*/scss/`; non-theme components generally use a top-level `styles.css`.
- Tests follow Moodle layout (`*/tests/*`) with PHPUnit files ending in `_test.php`; use `--filter` for targeted method execution.
- Node version is constrained by `server/moodle/package.json` (`>=22.11.0 <23`); mismatched versions fail Grunt early.
- Local contribution workflow in this repo uses:
  - `.github/commit-template.txt` with Lore-style trailers (`Constraint`, `Rejected`, `Confidence`, `Tested`/`Not-tested`)
  - `.github/PULL_REQUEST_TEMPLATE.md` sections for verification output, risk/rollback, and visual evidence for UI changes
