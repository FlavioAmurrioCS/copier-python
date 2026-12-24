# copier-python Change Log

## v0.1.1 - 2026-12-24

### Fixed

- Release PRs get the required `report` check. prepare-release starts `main.yaml` on `chore/release`, because a PR opened with the workflow token doesn't start `pull_request` runs.

## v0.1.0 - 2026-12-24

### Added

- The template, taken from yurt: mise-pinned tools, pre-commit with ruff, ty, pyrefly and vale, CI with one required `report` check, and changie releases to PyPI.
- Questions for the project and module names, description, CLI or library, oldest Python version and author.
- Lock files from `mise lock` and `uv lock` on the first copy.

### Changed

- ty and pyrefly don't require `@override` when `min_python` is 3.11, since `typing.override` needs Python 3.12.
