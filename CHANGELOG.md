# copier-python Change Log

## v0.13.0 - 2026-12-31

### Added

- The README of a new project has a badge with the test status on `main`.

## v0.12.0 - 2026-12-29

### Added

- Base projects list the `golangci-lint` hooks for Go, commented out. They need `system-hooks` v2026.12.29.

## v0.11.1 - 2026-12-28

### Fixed

- `ryl` skips `.changes/`, so a new entry from `changie new` passes lint.

## v0.11.0 - 2026-12-28

### Added

- `AGENTS.md` tells agents that work for outside contributors to disclose AI use, and links to the contributing guide. Base projects own that file, so add the lines by hand in an older one.

### Changed

- Update the shared configs from .dotfiles: .config/ryl.toml.

## v0.10.0 - 2026-12-27

### Added

- Release PRs can use a GitHub App, so their checks start without **Approve workflows to run**. [Set up the App](https://github.com/FlavioAmurrioCS/actions#use-your-own-github-app) in the `release-pr` environment. Without one, nothing changes. Base projects own `prepare-release.yaml` and need this change by hand.

## v0.9.1 - 2026-12-26

### Fixed

- `pytest tests/script_test.py` runs only that file. Before, `--cov` took the file name as its value, so every test ran.

## v0.9.0 - 2026-12-26

### Added

- Libraries get `tests/script_test.py` too, which runs `--help` for each command in `[project.scripts]`. It's skipped in a project without commands.

### Fixed

- Projects build when their import name differs from the project name. `pyproject.toml` now sets `module-name` for `uv_build` in that case.

## v0.8.1 - 2026-12-26

### Fixed

- Packages include the `LICENSE` file. `uv_build` left it out because `pyproject.toml` didn't set `license-files`.

## v0.8.0 - 2026-12-26

### Added

- The PR comment says when checks are running, on a new PR and after each push, and when they were cancelled. `base` projects own their `main.yaml`, so copy the `pending` and `cancelled` jobs into it by hand.

## v0.7.0 - 2026-12-26

### Changed

- The workflows use two actions from FlavioAmurrioCS/actions v1.7.0 in place of scripts: `python-dist-check` checks each built distribution, and `push-to-pr` pushes the lock files in `mise-lock.yaml`.

## v0.6.0 - 2026-12-25

### Added

- A `base` project type for repositories that aren't Python packages. It has the same tools, lint, Renovate and `mise-lock` setup, and optional changie releases. Python projects don't change.

## v0.5.1 - 2026-12-25

### Fixed

- The system-hooks pre-commit rev matches the version that mise installs, v2026.12.25.

## v0.5.0 - 2026-12-25

### Added

- After a release, `release.yaml` comments on each issue that the release closes, with links to the release and to the PR that closed it. It uses `release-comments` from FlavioAmurrioCS/actions v1.5.0, and counts only PRs that add a changie entry.

## v0.4.1 - 2026-12-25

### Fixed

- The `mise-lock` workflow installs the project's Python before `mise lock`, so uv can lock `pypi:` tools despite `UV_PYTHON_PREFERENCE=only-system`. It fails instead of pushing when mise can't lock a tool's dependencies.

## v0.4.0 - 2026-12-25

### Added

- A `mise-lock` workflow reruns `mise lock` on Renovate PRs that change the mise config and pushes the updated lock files. Renovate's hosted app can't lock `pypi:` tools, since its environment lacks uv. Approve the pushed commit's checks with **Approve workflows to run**.

## v0.3.0 - 2026-12-24

### Changed

- The "Template updates" section of `AGENTS.md` lists the steps for a manual `copier update`, including the conflict markers to look for and the lock files to refresh afterward.

## v0.2.2 - 2026-12-24

### Fixed

- The comment on `workflow_dispatch` in `main.yaml` no longer says that prepare-release starts the workflow.

## v0.2.1 - 2026-12-24

### Fixed

- prepare-release no longer starts a separate `main.yaml` run on the release branch, because checks from a `workflow_dispatch` run don't count for a PR. GitHub holds the release PR's own checks, so select **Approve workflows to run** on the PR.

## v0.2.0 - 2026-12-24

### Added

- Renovate's `copier` manager opens a PR in each project when a newer template version is out.

### Changed

- The template doesn't run Copier tasks, so neither `copier copy` nor `copier update` needs `--trust`. After a copy, run the commands that Copier prints: `git init`, `mise trust`, `mise install`, `mise lock` and `uv lock`. A project on v0.1.x needs one `copier update --trust` to reach this version, because Copier also renders the old version, which had tasks.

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
