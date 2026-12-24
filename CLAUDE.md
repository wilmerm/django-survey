# Agent instructions (autonomous mode)

These rules apply to any coding agent invoked from an issue or pull request in this repository.

## Project

- `django-surveyplus`: a reusable Django app published on PyPI. The package lives in `src/survey/`.
- `tests/app/` is a minimal Django project used only to run the app (`manage.py` points to `tests.app.settings`, SQLite).
- Default branch: `main`.

## Git

- Work only on your own branch: the one created for this issue, or the PR branch you were invoked on.
- Commit and push only to that branch. Never push to `main`. Never force push, rewrite published history, or delete branches or tags.
- Never merge, approve, or mark a pull request ready for review. Leave the PR prepared (pre-filled link or draft).
- Never modify CI workflows, secrets, repository settings, or release configuration.
- Never bump the package version or publish to PyPI.

## Plan first

- If the issue has the `plan-first` label and the repository owner has not replied with an approval
  (`@claude aprobado` or `@claude approved`), post a concise plan as a comment and stop without changing files.

## Validation

Dependencies are installed and `PYTHONPATH=src` is set by the workflow. Run:

- `python manage.py check`
- `python manage.py makemigrations --check --dry-run` (create migrations only when models change, with `python manage.py makemigrations survey`)
- `python manage.py test`

The test suite is currently empty: when you change behavior, add tests in `src/survey/tests.py`.
Use synthetic data only. Never use real credentials or external services.

## Scope

- Stay within the issue's objective, acceptance criteria, and exclusions.
- Keep compatibility with the Django versions declared in `pyproject.toml` unless the issue says otherwise.
- If something material is unclear or out of scope, ask in a comment and stop.
- Code in English; comments and docstrings in Spanish.

## Report

Before finishing, comment on the issue or PR in Spanish for the owner:

- What changed (files and a short summary).
- Validation run, results, and anything not run.
- Risks, open questions, and deferred work.
- Suggested PR title and description in English.
