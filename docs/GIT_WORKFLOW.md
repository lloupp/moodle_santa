# Git Workflow (Moodle Windows Bundle)

## Branch model
- `main`: stable branch.
- `feature/<short-name>`: new functionality.
- `fix/<short-name>`: bug fixes.
- `docs/<short-name>`: documentation/process updates.

## Daily flow
1. Create/update branch from `main`.
2. Make focused changes (small, reviewable commits).
3. Run relevant checks in `server/moodle`:
   - `grunt eslint`
   - `grunt stylelint`
   - `vendor/bin/phpunit` (or targeted suite)
4. Open PR using `.github/PULL_REQUEST_TEMPLATE.md`.
5. Merge after review and passing checks.

## Commit message protocol (Lore)
Use intent-first subject and trailers:
- `Constraint:`
- `Rejected:`
- `Confidence:`
- `Scope-risk:`
- `Directive:`
- `Tested:`
- `Not-tested:`

Optional helper:
```bash
git config commit.template .github/commit-template.txt
```

## Security notes
- Never commit real secrets or machine-specific paths.
- Keep `server/moodle/config.php` out of version control.
- Prefer sharing sanitized examples/docs for configuration.
