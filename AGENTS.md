# Repository Guidelines

## Project Structure & Module Organization
This repository is a **Windows Moodle bundle** (Moodle + Apache + MariaDB + PHP).

- Root: launch helpers (`Start Moodle.exe`, `Stop Moodle.exe`, `executa_cron.bat`) and user-facing `README.txt`.
- `server/`: packaged runtime stack (XAMPP-style layout).
  - `server/moodle/`: main Moodle application code.
  - `server/moodledata/`: runtime file storage (treat as environment data, not source).
  - `server/apache/`, `server/mysql/`, `server/php/`: bundled services/binaries.
- `icones site/`: branding/image assets.

When editing application logic, work inside `server/moodle/` and keep infra binaries unchanged unless the task explicitly requires it.

## Build, Test, and Development Commands
Run commands from `server/moodle/` unless noted.

- `grunt` — full frontend build pipeline.
- `grunt js` / `grunt css` — build JS or styles only.
- `grunt eslint` / `grunt stylelint` / `grunt gherkinlint` — lint JS, CSS/SCSS, and Gherkin.
- `php admin/tool/phpunit/cli/util.php` — generate PHPUnit config.
- `vendor/bin/phpunit` — run PHP unit tests.
- Windows runtime smoke test (repo root): launch `Start Moodle.exe`, verify `http://localhost/`, then stop with `Stop Moodle.exe`.

## Coding Style & Naming Conventions
- Follow Moodle standards in `server/moodle/phpcs.xml.dist`, `.eslintrc`, and `.stylelintrc`.
- PHP: Moodle/PHPCS conventions, `snake_case` variables, `StudlyCaps` classes.
- JS: AMD/ES module patterns used by Moodle components; pass ESLint before PR.
- Keep changes minimal and localized; avoid introducing new dependencies.

## Testing Guidelines
- Prefer targeted tests near changed code (`*/tests/`).
- Name tests descriptively by behavior (e.g., `test_user_cannot_submit_after_deadline`).
- For non-trivial changes: run lint + relevant PHPUnit scope; for UI/CSS changes include manual browser verification notes.

## Commit & Pull Request Guidelines
This package may be distributed without full Git history; use the local convention:

- Commit messages should use **Lore protocol**: intent-first subject + trailers (`Constraint:`, `Rejected:`, `Confidence:`, `Tested:`, `Not-tested:`).
- PRs should include: purpose, changed paths, verification commands/output, risk/rollback notes, and screenshots for visible UI updates.
