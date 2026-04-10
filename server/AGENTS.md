# Moodle Agent Instructions

This document provides instructions for AI agents working on the Moodle codebase.

## Build, Lint, and Test Commands

### Build

- **PHPUnit Configuration:**
  ```bash
  php admin/tool/phpunit/cli/util.php
  ```
  This command generates the `phpunit.xml` file, which is required to run the PHPUnit tests.

- **JavaScript:**
  ```bash
  grunt js
  ```
  This command builds all the JavaScript files, including AMD and YUI modules.

- **CSS:**
  ```bash
  grunt css
  ```
  This command compiles all the SCSS files and processes the CSS files.

- **All:**
  ```bash
  grunt
  ```
  This is the default task and will run all the necessary build steps.

### Lint

- **PHP:**
  ```bash
  vendor/bin/phpcs --standard=moodle
  ```
  This command checks the PHP files against the Moodle coding standards.

- **JavaScript:**
  ```bash
  grunt eslint
  ```
  This command checks the JavaScript files using ESLint. You can also run it for specific parts of the codebase:
  ```bash
  grunt eslint:amd
  grunt eslint:yui
  ```

- **CSS:**
  ```bash
  grunt stylelint
  ```
  This command checks the CSS and SCSS files using Stylelint.

- **Gherkin:**
  ```bash
  grunt gherkinlint
  ```
  This command checks the Gherkin feature files.

### Test

- **Run all tests:**
  ```bash
  vendor/bin/phpunit
  ```

- **Run a single test file:**
  ```bash
  vendor/bin/phpunit path/to/your_test.php
  ```

- **Run a single test method:**
  ```bash
  vendor/bin/phpunit --filter your_test_method_name
  ```

- **Run a test suite:**
  ```bash
  vendor/bin/phpunit --testsuite your_testsuite_name
  ```
  The available test suites are defined in `phpunit.xml.dist`.

## Code Style Guidelines

### PHP

- Moodle has its own custom PHP_CodeSniffer ruleset, named "moodle". Please adhere to these rules.
- **Imports:** Use `use` statements for all classes.
- **Formatting:** Follow the PSR-12 standard.
- **Types:** Use strict types (`declare(strict_types=1);`) in all new files. Use type hinting for all function arguments and return types.
- **Naming Conventions:**
    - Classes: `StudlyCaps`.
    - Methods: `camelCase`.
    - Variables: `snake_case`.
    - Constants: `UPPER_CASE_SNAKE_CASE`.
- **Error Handling:** Use exceptions for error handling.

### JavaScript

- Moodle uses ESLint to enforce JavaScript coding standards.
- **Imports:** Use ES6 modules (`import`/`export`).
- **Formatting:** Follow the Prettier configuration in the project.
- **Types:** JSDoc is used for type hinting.

### CSS

- Moodle uses Stylelint to enforce CSS and SCSS coding standards.
- **Formatting:** Follow the Stylelint configuration in the project.
- **Naming Conventions:** Use BEM (Block, Element, Modifier) naming conventions for CSS classes.

### General

- **Comments:** Add comments to explain complex logic. Do not add comments for obvious code.
- **Commits:** Write clear and concise commit messages.
