# Reusable workflows for Python projects

Reusable GitHub Actions workflows to check and release Python projects with [python-semantic-release](https://python-semantic-release.readthedocs.io/).

## How releases work

- Pull requests are merged with a merge commit, so all individual commits are preserved. The merge commit uses the pull request title as its message.
- Pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat: add PBKDF2 login` or `fix: handle block time`. The `pr-title` workflow checks this.
- On every push to the default branch, the `release` workflow determines the next version from the new commits. `feat` leads to a minor release, `fix` and `perf` to a patch release, and a breaking change (`feat!:`) to a major release. Other types like `docs` or `ci` do not create a release.
- A release consists of a tag and a GitHub Release with generated release notes. No commit is pushed, so the default branch can stay protected. The package version is derived from the tag at build time, e.g. with [hatch-vcs](https://github.com/ofek/hatch-vcs).
- Wheel and sdist are attached to the GitHub Release and uploaded as workflow artifact `dist`.

Commits on the branches don't need to follow Conventional Commits. Note that commits which do (e.g. `feat: ...`) are counted as well.

## Workflows

### `pr-title.yml`

Checks the pull request title.

```yaml
name: pr-title
on:
  pull_request:
    types: [opened, edited, reopened, synchronize]
permissions:
  pull-requests: read
jobs:
  pr-title:
    uses: franzs/python-workflows/.github/workflows/pr-title.yml@v1
```

### `release.yml`

Creates the release. Outputs: `released` (`"true"` if a release was created), `version` and `tag`.

Publishing to PyPI with [Trusted Publishing](https://docs.pypi.org/trusted-publishers/) cannot be done in a reusable workflow, so it is a job of the calling workflow:

```yaml
name: release
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  release:
    uses: franzs/python-workflows/.github/workflows/release.yml@v1
    permissions:
      contents: write
  pypi:
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/project/<project>/${{ needs.release.outputs.version }}/
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: dist
          path: dist/
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086 # v1.14.3
```

On PyPI, register the calling workflow (`release.yml`) and the environment `pypi` as Trusted Publisher.

### `python-ci.yml`

Checks a project managed with [uv](https://docs.astral.sh/uv/): `ruff check`, `ruff format`, `mypy` and `pytest` on several Python versions. ruff, mypy and pytest must be dev dependencies, and `uv.lock` must be up to date.

Inputs:

- `python-versions`: JSON list of the Python versions for the tests, default `["3.11", "3.12", "3.13", "3.14", "3.15"]`. Only released versions: pre-releases often fail because dependencies don't support them yet.
- `mypy`: whether to run mypy, default `true`.
- `pytest-args`: arguments for pytest, default `--cov` (needs pytest-cov).

Project-specific jobs stay in the calling workflow. A `quality-gate` job waiting for all jobs gives a single required check for branch protection that doesn't change with the Python versions:

```yaml
name: ci
on:
  pull_request:
permissions:
  contents: read
jobs:
  python:
    uses: franzs/python-workflows/.github/workflows/python-ci.yml@v1
    permissions:
      contents: read
  quality-gate:
    name: quality-gate
    if: always()
    needs: [python]
    runs-on: ubuntu-latest
    steps:
      - name: Check results of all jobs
        env:
          RESULTS: ${{ join(needs.*.result, ' ') }}
        run: |
          echo "Results: $RESULTS"
          for result in $RESULTS; do
            [ "$result" = success ] || exit 1
          done
```

## Project requirements

- A build backend deriving the version from the git tag, e.g. hatchling with hatch-vcs.
- A python-semantic-release configuration in `pyproject.toml`:

  ```toml
  [tool.semantic_release]
  allow_zero_version = true  # first release is 0.1.0 instead of 1.0.0
  major_on_zero = false      # breaking changes in 0.x only bump the minor version
  tag_format = "v{version}"

  [tool.semantic_release.commit_parser_options]
  ignore_merge_commits = false  # the merge commit carries the pull request title
  ```

- Repository settings: allow merge commits only, with the pull request title as default commit message.

## Dependency updates

[Renovate](https://docs.renovatebot.com/) keeps dependencies current. It runs weekly in this repository (`renovate.yml`) for all repositories that have a Renovate configuration and on which the private Renovate GitHub App is installed. The app's client ID is the variable `RENOVATE_CLIENT_ID` and its private key the secret `RENOVATE_PRIVATE_KEY`, both in the environment `renovate`, which is restricted to `main`.

The shared configuration is the preset `default.json`:

- One pull request for updates of GitHub Actions and one for Python dependencies. Major updates and the weekly lock file maintenance get their own pull requests.
- Pull request titles and commit messages follow Conventional Commits, e.g. `chore(deps): update dependency ruff to v0.17.7` or `fix(deps): ...` for runtime dependencies, so the `pr-title` check passes.
- Only releases that are at least 3 days old are proposed.
- No dependency dashboard issue.
- Versions in workflow variables ending in `_VERSION` are updated if a comment names their source:

  ```yaml
  env:
    # renovate: datasource=pypi depName=python-semantic-release
    PSR_VERSION: 10.7.0
  ```

To enable Renovate for a project, install the GitHub App on its repository and add a `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>franzs/python-workflows"]
}
```

To apply the 3 days to indirect dependencies in `uv.lock` as well, add to `pyproject.toml`:

```toml
[tool.uv]
exclude-newer = "3 days"
```
