# Repository Guidelines

## Project Structure & Module Organization

This is a small Python 3.10+ library. `prestamos.py` contains the loan operations and their rules in docstrings; `test_prestamos.py` contains pytest tests. `catalogo.py` handles JSON persistence, `reporte.py` prints a sample report, and `ai-log.md` records project decisions. Keep generated `prestamos.json` and Python/pytest caches out of Git; `.gitignore` already excludes them.

## Build, Test, and Development Commands

There is no separate build step. From the repository root:

- `python -m pytest` runs the full test suite.
- `python reporte.py` exercises the sample workflow and prints a loan report. It also writes `prestamos.json`; do not commit that generated file.

Use only Python’s standard library in application code. `pytest` is the sole permitted test dependency.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, `snake_case` functions and variables, and uppercase constants. Keep functions small and follow the Spanish-language names and messages already used in the API. Store money as integer cents (for example, `50` means S/ 0.50); avoid floating-point currency values.

## Testing Guidelines

Add tests to `test_prestamos.py`, following its fixture helper and descriptive `test_<function>_<behavior>` naming. Write tests before implementation when following the project’s TDD workflow. Derive expected behavior from the function docstrings, including boundary cases. Run `python -m pytest` after changes; do not alter or remove a test just to make it pass.

## Commit & Pull Request Guidelines

The available history contains only the initial commit, so no established commit convention can be inferred. The project README uses short Conventional Commit-style subjects, such as `test: devolver (RED)`, `feat: devolver`, and `fix: <summary>`; keep commits focused and make the test (RED) commit before its implementation (GREEN). Pull requests should describe behavior changes, list verification commands and results, and link the relevant issue or task when available.

## Repository Constraints

Do not modify `catalogo.py` or `reporte.py`. Preserve the exact error messages specified in `prestamos.py` docstrings, and do not add application dependencies. Keep `ai-log.md` updated when the exercise workflow requires recording prompts, decisions, or discovered bugs.
