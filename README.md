# copier-python

[![Tests](https://github.com/FlavioAmurrioCS/copier-python/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/FlavioAmurrioCS/copier-python/actions/workflows/test.yaml?query=branch%3Amain)
[![GitHub Release](https://img.shields.io/github/v/release/FlavioAmurrioCS/copier-python)](https://github.com/FlavioAmurrioCS/copier-python/releases)

A [Copier](https://copier.readthedocs.io/) template for Python packages, taken
from [yurt](https://github.com/FlavioAmurrioCS/yurt). A Python project gets
everything below. The `base` type gives other repositories the same tools, lint
and Renovate setup.

- **Tools pinned with mise:** uv, every supported Python, changie, vale, ryl,
  rumdl, tombi, zizmor and arbitre, with a lockfile for Linux, macOS and
  Windows.
- **Strict checks in pre-commit:** ruff enables every rule, and ty and
  pyrefly run in strict mode. vale checks docs and commit messages. A change to
  `src/` fails the changelog check until it has a changie entry.
- **CI in one required check:** lint, tests on every supported Python plus
  macOS and Windows, and a build and install check of the package. A `report`
  job posts one PR comment and fails when any job fails. The comment also says
  when a run is in progress.
- **Releases from changelog entries:** changie entries open a release PR.
  Merging it tags the release and publishes to PyPI with trusted publishing.
  The distributions get sigstore signatures. Each issue the release closes
  gets a comment that links to the release.
- **Renovate** from the shared
  [renovate-config](https://github.com/FlavioAmurrioCS/renovate-config) preset.

## Create a project

```sh
copier copy https://github.com/FlavioAmurrioCS/copier-python.git my-project
cd my-project
git init --initial-branch=main
mise trust
mise install
mise lock
uv lock
mise run setup
mise run lint
mise run test
```

Use the full URL, not `gh:FlavioAmurrioCS/copier-python`. Copier saves it in
`.copier-answers.yml`, and Renovate can't look up new template versions from the
short form.

The template doesn't run tasks, so Copier doesn't need `--trust`. The lock files
come from `mise lock` and `uv lock` instead.

| Question | Default | Notes |
| --- | --- | --- |
| `project_name` | | PyPI name, such as `my-tool` |
| `module_name` | `project_name` with `_` for `-` | Import name |
| `description` | `A Python package.` | |
| `project_type` | `cli` | `cli` adds a console script and a subcommand skeleton. `library` doesn't. `base` isn't a Python package, see below. |
| `min_python` | `3.11` | CI tests every version from it to 3.15 |
| `releases` | `true` | `base` only: changie releases, a changelog and GitHub Releases |
| `author_name`, `author_email`, `github_owner` | Flavio's | |

## Repositories that aren't Python packages

`project_type=base` leaves out the package, its tests and PyPI. Skip `uv lock`
and `mise run test` in the steps above.

Updates keep these files the same in every base repository: the vale, ryl,
tombi and worktree configs in `.config/`, and `mise-lock.yaml`. The rest is a
starting point that the repository then owns, such as `main.yaml`,
`.pre-commit-config.yaml` and `.config/mise/config.toml`. `copier update`
leaves those alone, and Renovate updates the versions in them.

## After creating a project

Copier can't change GitHub or PyPI settings. Set these once per repository:

1. **Repository settings:** allow squash merging only. Turn on the "Allow
   auto-merge" and "Automatically delete head branches" settings.
2. **Branch protection on `main`:** require the `report` status check from
   GitHub Actions, 1 approving review and linear history. Block force pushes.
3. **Apps:** install Renovate and
   [renovate-approve](https://github.com/apps/renovate-approve) on the
   repository, so non-major updates merge once `report` passes.
4. **PyPI:** add a trusted publisher for `release.yaml` with the environment
   `pypi`, and create that environment in the repository.

## Update a project

Renovate's `copier` manager opens a PR when a newer template version is out.
To update by hand:

```sh
copier update
```

Copier merges the template changes since the project's recorded version and
keeps local edits. Run `mise lock` and `uv lock` afterward, since an update
doesn't touch the lock files. It leaves `README.md`, `CHANGELOG.md`, `src/`, `tests/`
and the vale vocabulary alone after the first copy.

## Move an existing project onto the template

For a project that copied this setup by hand, render the template over it on a
new branch. Pass every answer, and set `copyright_year` to the year in its
`LICENSE`. If the import name isn't the project name with `_` for `-`, add
`-d module_name=`:

```sh
git switch -c copier-template
copier copy --defaults --overwrite \
  -d project_name=my-tool -d "description=A Python package." \
  -d project_type=cli -d min_python=3.11 \
  -d "author_name=Your Name" -d author_email=you@example.com \
  -d github_owner=FlavioAmurrioCS -d copyright_year=2026 \
  https://github.com/FlavioAmurrioCS/copier-python.git .
```

Then:

1. Put back the project's version in `pyproject.toml`. The template sets
   `0.0.0`.
2. Delete `.changes/unreleased/Added-initial.yaml` if the project has
   releases. Updates don't add it back.
3. If the last release's tag starts with `v`, add `.changes/vX.Y.Z.md` for
   it. The next version counts up from there. Without the `v`, leave the file
   out. `release.yaml` would find no `vX.Y.Z` tag, and release the new
   code under the old version.
4. Review `git diff` and restore the project's own changes. Copier keeps an
   existing `README.md`, `CHANGELOG.md`, `src/`, `tests/` and vale
   vocabulary.
5. For a `cli` project, make sure the command has a `--version` option. The
   package check in CI runs it.
6. If the project used `hatch-vcs`, delete the `_version.py` that it generated.
   The new `.gitignore` doesn't cover it.
7. Run `mise lock`, `uv lock`, `mise run lint` and `mise run test`.
8. Commit, then run `copier update`. It shouldn't change any files. If it
   does, an answer doesn't match the project.

Before you merge the first release PR:

- **PyPI:** add `release.yaml` with the `pypi` environment as a trusted
  publisher. Merging the release PR publishes the package.
- **Version:** a `Removed` entry leads to a major release. Dropping a Python
  version is one example. For a minor release, run the `prepare-release`
  workflow with `minor`. If you left out the file in step 3, run it with the
  full `vX.Y.Z` instead. A later push to `main` that changes
  `.changes/unreleased/` sets the version back to automatic, so run it again.

After the merge, Renovate's `copier` manager opens a PR for each template
release.

## Develop the template

Set up the tools and the pre-commit hooks once, then lint this repo's own
files. The lint skips `template/` and `base/`, which CI checks in each rendered
project.

```sh
mise install
mise run setup
mise run lint
```

Files under `template/` ending in `.jinja` are rendered, and the rest are
copied as they are. The workflows wrap GitHub's `${{ }}` expressions in
`{% raw %}` blocks.

```sh
mise run render /tmp/demo          # a command-line project
mise run render /tmp/demo library  # a library
mise run render /tmp/demo base     # not a Python package
```

CI renders every type and runs each project's lint, and the tests and build of
the Python ones.

`base/` is a separate template folder. Where a file is the same as in
`template/`, it's a symbolic link, so change it in one place. Renovate skips the
linked workflow through `ignorePaths`.

### Configs shared with .dotfiles

Change `template/.config/ryl.toml` and `template/.config/tombi.toml` in
[.dotfiles](https://github.com/FlavioAmurrioCS/.dotfiles), not here.
`sync-dotfiles.yaml` copies them every Monday and opens a PR with a changelog
entry. A direct change here is undone by the next sync. To sync right away, run
`gh workflow run sync-dotfiles.yaml`.

## Releases

`copier update` and Renovate read the template's tags, and `CHANGELOG.md` tells
projects what changed. Add a changie entry with `changie new` for each change
under `template/` or `base/`, or to `copier.yml`. Changes to this repo's own
tooling don't need one. Neither do Renovate's PRs. The next release includes
their updates. To release one sooner, such as new vale styles, add an entry to
its PR.

The entry kinds set the next version, from a project's point of view:

- **Removed** is a major bump. Use it for any change that needs manual work in
  projects, such as a renamed question or a moved file.
- **Added, Changed and Deprecated** are minor.
- **Fixed and Security** are patch.

When entries reach `main`, `prepare-release.yaml` opens or updates a
`chore(release): vX.Y.Z` PR that updates the changelog. Merging it makes
`release.yaml` tag the merge commit and create the GitHub Release. To pick the
version, run `gh workflow run prepare-release.yaml -f version=minor`.

GitHub holds the checks on the release PR until someone selects **Approve
workflows to run**. To skip that step, here or in a project, set up a
[GitHub App](https://github.com/FlavioAmurrioCS/actions#use-your-own-github-app)
in the `release-pr` environment. Base projects own their `prepare-release.yaml`.
Add the `environment`, `app` step and `token` by hand in an older one.
