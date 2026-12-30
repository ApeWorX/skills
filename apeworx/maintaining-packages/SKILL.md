---
name: apeworx-maintainer
description: |
  ApeWorX organization conventions for maintaining Python repositories in the ApeWorX GitHub organization.
  Use when creating, modernizing, or maintaining an ApeWorX repository (core libraries, Ape and its plugins,
  SDKs, and other ApeWorX packages), including its CI workflows, required status checks, dependency lockfile,
  Python version support, and releases.
  Builds on the general `python-packages` skill.
compatibility: Requires uv installed
---

# Overview

This skill specifies the conventions for repositories in the [ApeWorX](https://github.com/ApeWorX) GitHub organization.
It applies to new and existing repositories alike.

Start with the general `python-packages` skill (`development/python-packages`) for project layout,
`pyproject.toml`, dependency groups, ruff, mypy, prek, typing, and general CI and publishing advice.
This skill only adds or overrides what is specific to ApeWorX.

Project documentation in ApeWorX repositories is managed with `sphinx-ape`,
which goes in the `docs` dependency group.

## Repository Files Inherited from `ApeWorX/.github`

The [`ApeWorX/.github`](https://github.com/ApeWorX/.github) repository provides organization-wide defaults
for every ApeWorX repo. A file with the same name in a project repo **replaces** the org default entirely,
so these files drift out of date in every repo that carries its own copy.

**Do not add these to a project repo** (and remove them when modernizing an existing one):

1. `.github/ISSUE_TEMPLATE/` (any `bug.md`, `feature.md`, `work-item.md`, `*.yml` forms, or `config.yml`)
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `SECURITY.md`, `.github/FUNDING.yml`, or a `CONTRIBUTING.md` that only repeats the org one

If a project truly needs something different, change it in `ApeWorX/.github` so every repo gets it.

## GitHub Actions

Keep CI to the standard workflow set, and copy it from a recently modernized reference repo
(see [Reference Repositories](#reference-repositories)) rather than writing it from scratch:

| File | Contents |
|------|----------|
| `.github/workflows/test.yaml` | Jobs `linting`, `type-check` and `functional` (`os` x Python version matrix) only |
| `.github/workflows/prtitle.yaml` | Thin caller of `ApeWorX/.github/.github/workflows/prtitle.yaml@main` on `pull_request` (see the snippet below) |
| `.github/workflows/draft.yaml` + `.github/release-drafter.yml` | Release Drafter |
| `.github/workflows/publish.yaml` | Thin caller of the org `ApeWorX/.github/.github/actions/publish@main` composite action (see the snippet below) |
| `.github/workflows/docs.yaml` | Only if the project has `docs/` |

**Important Notes**

1. Keep the job names that the repository's ruleset already requires as status checks.
   Check the repository's ruleset before changing job names.
   Do not change the PR title caller's trigger or job id,
   or the required checks will stop reporting and block every PR.
   `ApeWorX/ape` core is an exception to the standard workflow set:
   its ruleset requires `test (<os>, <py>)`, `build (<py>, full|slim)`, `docs`, `fuzzing`, and `validate-pr`
   (along with `linting` and `type-check`),
   and it has its own `codeql.yml`, `stale-prs.yml`, and `build.yaml`. Preserve these.
2. If a change adds, removes, or renames matrix entries or jobs (e.g. adding a new Python version,
   dropping an unsupported one, or adding macOS runners),
   the repository ruleset's required checks must be updated by a maintainer after the change merges.
   Point this out in the PR description.
3. **Do not add "package smoke test" jobs.** That means no `package` / `build` / `wheel` / `sdist` job that runs
   `uv build` or `python -m build`, pins a minimum `setuptools` with `--build-constraint`, runs `twine check`,
   or installs the built wheel into a scratch venv to import it or check `py.typed`.
   The test suite already imports the package, and the org publish action builds the sdist and wheel on release.
   These jobs only add CI minutes and per-repo drift.
4. Do not add other extra workflows (CodeQL, stale PRs, Dependabot, benchmarks) or extra jobs unless a maintainer asks.
5. Use `astral-sh/setup-uv` with `uv run --group <group> ...`.
6. For Ape plugins, the test job runs the suite with `uv run ape test` (e.g. `uv run --group test ape test`).
7. When modernizing an existing repo, diff it against the reference repo and **remove** anything the reference
   doesn't have. Don't add new checks "for safety." Preserve repository-specific exceptions such as `ApeWorX/ape` core.
8. Trigger test workflows on `push: branches: [main]` plus `pull_request`,
   not on a bare `push` plus `pull_request`:

   ```yaml
   on:
     push:
       branches: [main]
     pull_request:
   ```

   Otherwise, a push to a PR branch in the same repository runs the matrix twice.
   The `github.head_ref || github.run_id` concurrency group does not cancel the duplicate,
   because `github.head_ref` is empty for `push` events.

### PR Title Caller

The PR title caller must use `pull_request` with `permissions: contents: read`
and no `secrets: inherit`:

```yaml
name: PR Title

on:
  pull_request:
    types:
    - opened
    - edited
    - synchronize
    - reopened

permissions:
  contents: read

jobs:
  check-title:
    uses: ApeWorX/.github/.github/workflows/prtitle.yaml@main
```

As described in `python-packages`, never use `pull_request_target` for this or any other workflow that handles PR code.

Rely on this shared PR title check for commit message conventions.
Do not add a separate commit-message (commitlint) workflow, even if a reference repo still has one,
and remove existing commit-message workflows when modernizing a repo.

### Publish Caller

Publishing uses a thin per-repo caller so PyPI Trusted Publishing still sees this repo's `publish.yaml`.
It runs on `release: types: [published]`, which fires for every published release, including prereleases
(`released` does not fire for prereleases).
The job grants `id-token: write` and does **not** use a GitHub environment:

```yaml
name: Release

on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: ApeWorX/.github/.github/actions/publish@main
```

Before a repository's first release, a trusted publisher must be configured on PyPI
for the repository and the `publish.yaml` workflow, with no environment.

### Docs Workflow

In the docs workflow, after installing the documentation dependencies, add the virtual environment to `$GITHUB_PATH`
so that the virtual environment and `sphinx-ape` are available in later steps
(see `ape-foundry`'s [`.github/workflows/docs.yaml`](https://github.com/ApeWorX/ape-foundry/blob/main/.github/workflows/docs.yaml)):

```yaml
- name: Install Dependencies
  run: uv sync --group docs

- name: Add venv to PATH
  run: echo "${{ github.workspace }}/.venv/bin" >> $GITHUB_PATH
```

Do not use `source .venv/bin/activate`, which only affects the step it runs in.

## Lockfiles

ApeWorX libraries intentionally do **not** commit `uv.lock`.
Without a lockfile, CI resolves the newest dependency versions allowed by the constraints on every run,
so when a new dependency release breaks a library, the next CI run fails and flags it
for maintainers to handle.
This overrides the general lockfile advice in `python-packages`.

1. Keep `uv.lock` in `.gitignore`
2. Do not use `uv run --locked` or `uv sync --locked` in CI
3. Do not open PRs that only raise dependency lower bounds (e.g. Dependabot floor bumps).
   Open lower bounds are not install failures, since nothing pins the resolved versions

## Python Version Support

Follow the Python version guidance in `python-packages`, including keeping `requires-python`,
the classifiers, ruff's `target-version`, and the CI matrix in sync.

How far back a package supports depends on its usage:

- Core libraries, Ape and its plugins, and other widely used libraries we maintain
  should support the minimum supported Python version as best as possible
- A lesser-used package may set a higher floor if it needs a feature only available on a more recent Python version,
  as long as it is not a dependency of one of our more popular libraries

## Private Repositories and CI

New projects typically start as a **private** repository,
and stay private until the PyPI package name has been reserved (e.g. by publishing an initial release),
so that the name can't be claimed by someone else before the project is announced.

GitHub Actions minutes on private repositories count against the organization's limited monthly quota,
while standard runners on public repositories are free.
macOS runners are billed at 10x the Linux rate (and each job is rounded up to a full minute),
so they will exhaust the quota very quickly.

**While the repository is private:**

1. Only use `ubuntu-latest` runners in CI (keep the full Python version matrix)
2. Do not add `macos-latest` (or Windows) runners to the test matrix
3. Add `concurrency` with `cancel-in-progress: true` to avoid paying for superseded runs

**Once the repository is made public:** add `macos-latest` back to the test matrix,
and have a maintainer add the new required checks to the repository's ruleset.

## Merging and Branch Rules

Keep `main` append-only. Changes normally land through pull requests, and direct pushes to `main` are disabled
except for maintainer overrides when an urgent fix is needed.

Configure every repository to allow **squash merges only**, with the squash commit title set to the pull request title
and the commit message left blank. These are per-repository settings.
The standard ruleset for `main` requires a pull request with one approval, dismisses stale approvals,
requires the shared PR title check and the repository's other CI checks, and keeps linear history.
Maintainers use the admin bypass only for exceptional fixes.

### Private Security Advisory Fixes

Test fixes from private security advisories locally before landing them,
because GitHub Actions do not run in the temporary private forks for advisories.
Do not use the advisory's **Merge pull request(s)** button:
it writes a commit titled `Merge commit from fork` and bypasses rulesets.

Instead, a maintainer lands the fix as follows:

1. Check out the advisory fork branch and squash its changes onto `main` into one commit with a conventional title,
   such as `fix(security): <summary> (GHSA-xxxx-xxxx-xxxx)`, and no body
2. Push that commit to `main` using the admin bypass
3. Add the fix by hand to the Release Drafter draft, as described in [Releases](#releases)
4. Close the advisory fork and publish the advisory
5. Link the release note entry to the published advisory once it is published

## Releases

1. Release Drafter keeps a draft release up to date and **rewrites it on every push to `main`**.
   If you edit the draft (e.g. to change its version or notes), publish it before the next merge to `main`,
   or the edits may be overwritten
2. Publish the existing Release Drafter draft and keep its notes, which are built from merged pull request titles.
   Do not replace them with GitHub's auto-generated notes (such as `gh release create --generate-notes`),
   and do not create a duplicate release
3. Release Drafter only includes merged pull requests. Before publishing, add any change that landed
   without a pull request, such as a security fix pushed directly to `main`,
   and any change whose pull request is no longer visible.
   Use the same line format as the other entries and link to the commit,
   or to the security advisory for a published security fix. Verify the draft still contains these entries
   after any later push to `main`
4. Mark stable releases as **Latest**
5. Alpha and beta releases stay on their channel and only bump the number
   (e.g. `X.Y.Z-alpha.1` to `X.Y.Z-alpha.2`), unless a maintainer decides to move to the next channel

## Reference Repositories

When creating or modernizing a repository, diff it against a recently modernized repo of the same kind:

- Plugin: [`ape-sonic`](https://github.com/ApeWorX/ape-sonic)
- SDK: [`uniswap-sdk`](https://github.com/ApeWorX/uniswap-sdk)
- Library: [`py-solc-x`](https://github.com/ApeWorX/py-solc-x)
