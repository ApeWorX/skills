---
name: python-packages
description: |
  Best practices for developing a Python-based project.
  Use when creating a new project to ensure best practices according to ApeWorX development standards.
compatibility: Requires uv installed
---

# Overview

This skill specifies best practices for organization and tooling when developing Python projects.

## Prerequisites

Before using this skill, verify the user has:

- `uv` installed (https://docs.astral.sh/uv)
- A name for the project (e.g. `project-name`)
- An unused PyPI package name for the project (e.g. `package-name`), if developing as a new project

## Folder Structure

When creating a new project, use the following folder structure to organize the project in a consistent way:

```
[project-name]/                     # Root of project
├── pyproject.toml                  # Must include ape plugin entry point (if subcommand defined)
├── README.md                       # Top-level information about the project, must include Usage Guide
├── [package_name]/                 # Main project Python module
│   ├── __init__.py                 # Must contain top-level exports for package in `__all__`
│   ├── __main__.py                 # CLI command for package (if applicable), top-level `click.Group` must be `cli`
│   └── ...                         # Other package files (`types.py`, etc.)
├── tests/                          # Tests run with `ape test`
│   ├── conftest.py                 # Fixtures needed to run tests
│   ├── functional/                 # Organize functional/unit tests here
│   │   └── test_[component].py     # Test a specific functional component from the package
│   └── integration/                # Organize integration tests here (if there is a CLI or complex integration)
│       └── test_cli.py             # Test a specific functional component from the package
└── docs/                           # Project documentation, if requested (managed with `sphinx-ape`)
    ├── methoddocs/                 # Autodocs for package (add important classes, functions, etc.)
    ├── commands/                   # Autodocs for cli commands (if any)
    ├── userguides/                 # Any specific userguide(s) needed to explain how to use plugin
    └── conf.py                     # `sphinx-ape` config
```

### Key Files

#### **`pyproject.toml`**

This file is used for maintaining the project's Python package information,
use the [official packaging userguide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml)
for help setting up this file properly.

**Important Notes**

1. We prefer to use `setuptools-scm` to dynamically manage the version of the project using git tags.
   This makes releasing the package very easy:

```toml
[build-system]
requires = ["setuptools>=75.6", "wheel", "setuptools_scm[toml]>=5"]
build-backend = "setuptools.build_meta"
...

[project]
name = "[package-name]"
dynamic = [ "version" ]
...

[tool.setuptools_scm]
# NOTE: This is required for `setuptools_scm` to work
```

2. We prefer to use `dependency-groups` to manage dev-only dependencies:

```toml
...

[dependency-groups]
test = [  # `test` GitHub Action jobs uses this
    "pytest>=9.0,<10",  # Preferred testing framework
    "pytest-cov>=4.0,<5",  # Coverage analysis for package
    ...  # NOTE: Any other test-only dependencies
]
lint = [
    "ruff>=0.14",  # Unified linter and formatter
    "mypy>=1.16,<2",  # Static type analyzer
    ...  # NOTE: Add any required `types-*` packages required here
    "mdformat>=0.7",  # Auto-formatter for markdown
    "mdformat-gfm>=0.3.5",  # Needed for formatting GitHub-flavored markdown
    "mdformat-frontmatter>=0.4.1",  # Needed for frontmatters-style headers in issue templates
    "mdformat-pyproject>=0.0.2",  # Allows configuring in pyproject.toml
]
docs = [
    "sphinx-ape>=0.1,<1",  # Our preferred documentation plugin
]
dev = [
    "commitlint",  # Check for adherence to conventionalcommits
    "pre-commit",  # Ensure that linters are run prior to committing
    "pytest-watch",  # Automatic test watcher/runner
    "pytest-xdist",  # Multi-process test runner
    "ipdb",  # Debugger (Must activate with `export PYTHONBREAKPOINT=ipdb.set_trace`)
    {include-group = "test"},
    {include-group = "lint"},
    {include-group = "docs"},
]
```

#### **`README.md`**

This file is used on Github to display top-level information about project, how it should be used, etc.
It is important that this file have relevant information for downstream users in order to use it correctly.

**Important Notes**

1. It should contain an "Installation" section, which must describe dependencies required to use it.
   (Is this an Ape plugin or project requiring `eth-ape` installed? A Silverback bot requiring `silverback` installed?)
2. It should contain a "Usage Guide" section, which must describe the basic usage of the top-level exports from the package.
3. If our documentation plugin is configured for the project, this will become the "Quickstart Userguide" for the project.

#### **`tests/`**

Test organization is important for the project,
we typically segregate our test suite into "functional" (unit-level) tests and "integration" (system-level) tests.
Doing this makes it easy to run only the relevant tests when developing a new feature.

### Repository Files Inherited from `ApeWorX/.github`

The [`ApeWorX/.github`](https://github.com/ApeWorX/.github) repository provides organization-wide defaults
for every ApeWorX repo. A file with the same name in a project repo **replaces** the org default entirely,
so these files drift out of date in every repo that carries its own copy.

**Do not add these to a project repo** (and remove them when modernizing an existing one):

1. `.github/ISSUE_TEMPLATE/` (any `bug.md`, `feature.md`, `work-item.md`, `*.yml` forms, or `config.yml`)
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `SECURITY.md`, `.github/FUNDING.yml`, or a `CONTRIBUTING.md` that only repeats the org one

If a project truly needs something different, change it in `ApeWorX/.github` so every repo gets it.

### GitHub Actions

Keep CI to the standard workflow set, and copy it from a recently modernized repo
(e.g. [`ape-sonic`](https://github.com/ApeWorX/ape-sonic)) rather than writing it from scratch:

| File | Contents |
|------|----------|
| `.github/workflows/test.yaml` | Jobs `linting`, `type-check` and `functional` (`os` x Python 3.10-3.14 matrix) only |
| `.github/workflows/prtitle.yaml` | Thin caller of `ApeWorX/.github/.github/workflows/prtitle.yaml@main` on `pull_request` (see the snippet below) |
| `.github/workflows/commitlint.yaml` | Same as the org `commitlint.yaml` |
| `.github/workflows/draft.yaml` + `.github/release-drafter.yml` | Release Drafter |
| `.github/workflows/publish.yaml` | Thin caller of the org `ApeWorX/.github/.github/actions/publish@main` composite action |
| `.github/workflows/docs.yaml` | Only if the project has `docs/` |

**Important Notes**

1. Job names are the repository ruleset's required status checks (`linting`, `type-check`,
   `functional (<os>, <python>)`, `check-title / check`).
   Do not rename these jobs, change the PR title caller's trigger or job id, or inline the commitlint step,
   or the required checks will stop reporting and block every PR.
2. **Do not add "package smoke test" jobs.** That means no `package` / `build` / `wheel` / `sdist` job that runs
   `uv build` or `python -m build`, pins a minimum `setuptools` with `--build-constraint`, runs `twine check`,
   or installs the built wheel into a scratch venv to import it or check `py.typed`.
   The test suite already imports the package, and the org publish action builds the sdist and wheel on release.
   These jobs only add CI minutes and per-repo drift.
3. Do not add other extra workflows (CodeQL, stale PRs, Dependabot, benchmarks) or extra jobs unless a maintainer asks.
4. Use `astral-sh/setup-uv` with `uv run --group <group> ...`, and never commit `uv.lock`
   (keep it in `.gitignore`, and do not use `uv run --locked` / `uv sync --locked` in CI).
5. Use only the standard `test`, `lint`, `docs` and `dev` dependency groups (no extra groups like `style`).
6. In `.pre-commit-config.yaml`, use the upstream hook repos (`pre-commit-hooks`, `ruff-pre-commit`,
   `mirrors-mypy`, `mdformat`, `commitlint`), not `repo: local` hooks that shell out to `uv run`.
   Pre-commit should work without uv.
7. When modernizing an existing repo, diff it against the reference repo and **remove** anything the reference
   doesn't have. Don't add new checks "for safety."
8. **Never use `pull_request_target`**, including on the PR title caller
   (or `workflow_run` / `issue_comment` that act on PR code).
   Those triggers run with the base repository's trust.
   The PR title caller must use `pull_request` with `permissions: contents: read`
   and no `secrets: inherit`:

   ```yaml
   name: PR Title
   on:
     pull_request:
       types: [opened, edited, synchronize, reopened]
   permissions:
     contents: read
   jobs:
     check-title:
       uses: ApeWorX/.github/.github/workflows/prtitle.yaml@main
   ```

   Never check out, build, or run PR head code in a privileged workflow,
   and never set `allow-unsafe-pr-checkout`.

### Private Repositories and CI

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
and add the new required checks to the repository's ruleset.

