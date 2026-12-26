# Repository Guidelines

## Project Structure & Module Organization

This repository is currently an empty project scaffold. As implementation is added, keep production code under `src/`, tests under `tests/`, and static resources under `assets/`. Place project-level configuration files such as `README.md`, `package.json`, or `pyproject.toml` at the repository root. Group related modules by feature and keep generated output in `dist/` or `build/`, which should not be committed unless the project requires it.

## Build, Test, and Development Commands

No build system or test runner is configured yet. Once one is selected, document the canonical commands here and in `README.md`. Typical examples are:

- `npm install` and `npm run build` for JavaScript projects.
- `npm test` for the automated test suite.
- `python -m pytest` for Python projects.

Commands should run from the repository root and produce reproducible results.

## Coding Style & Naming Conventions

Follow the formatter and linter adopted by the project, with formatting enforced in CI where practical. Use two spaces for JSON, YAML, and JavaScript unless the chosen tool specifies otherwise. Use `PascalCase` for classes and components, `camelCase` for variables and functions, and `kebab-case` for directories and standalone asset names. Keep modules focused and avoid committing secrets or machine-specific settings.

## Testing Guidelines

Add tests alongside each meaningful feature, using the project’s configured framework. Name test files after the unit under test, such as `tests/user-service.test.js` or `tests/test_user_service.py`. Cover normal behavior, validation failures, and regressions. Run the full suite before opening a pull request and record any required coverage threshold once configured.

## Commit & Pull Request Guidelines

There is no Git history yet, so no existing commit convention can be inferred. Use concise imperative subjects, such as `Add user service tests`, and keep each commit focused. Pull requests should explain the change, identify testing performed, link the relevant issue when one exists, and include screenshots or sample output for user-facing changes. Call out configuration or migration steps explicitly.

## Security & Configuration Tips

Keep credentials in environment variables or a local, ignored `.env` file. Provide safe defaults in `.env.example`, review dependencies before adding them, and never commit private keys, tokens, or generated personal data.
