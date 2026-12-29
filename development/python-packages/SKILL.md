---
name: python-packages
description: |
  Best practices for organizing, packaging, testing, and releasing Python projects,
  for new projects and for modernizing existing ones.
  Use when creating, scaffolding, modernizing, or migrating a Python project or package,
  when setting up or updating `pyproject.toml`, dependency groups, ruff, mypy, prek, or uv,
  when setting up or fixing CI for a Python project,
  or when preparing a release or publishing to PyPI.
  Applies to libraries, applications, CLIs, and other Python projects.
compatibility: Requires uv installed
---

# Overview

This skill specifies best practices for organization, tooling, CI, and releases when developing Python projects.
It applies both when creating a new project and when modernizing an existing one.

> **ApeWorX contributors:** if you are working on a repository in the [ApeWorX](https://github.com/ApeWorX) GitHub organization,
> also follow the `apeworx-maintainer` skill (`apeworx/maintaining-packages`),
> which builds on this one with organization-specific conventions.

## Prerequisites

Before using this skill, verify the user has:

- `uv` installed (https://docs.astral.sh/uv)
- A name for the project (e.g. `project-name`)
- An unused PyPI package name for the project (e.g. `package-name`), if developing as a new project that will be published

## Modernizing an Existing Project

When bringing an existing project up to date, apply the same practices as for a new project:

1. Compare the project against this skill and bring `pyproject.toml`, tooling configuration, and CI in line with it
2. Replace older tooling (e.g. `setup.py`/`setup.cfg`, `flake8`/`black`/`isort`, `requirements-dev.txt`, `pre-commit` as a dependency)
   with the equivalents described below
3. Keep the project's existing behavior and public API; modernization should not change what the package does
4. Remove tooling and configuration that is no longer used, rather than leaving old and new setups side by side

## Folder Structure

When creating a new project, use the following folder structure to organize the project in a consistent way:

```
[project-name]/                     # Root of project
├── pyproject.toml                  # Project metadata, dependencies, and tool configuration
├── README.md                       # Top-level information about the project, must include Usage Guide
├── [package_name]/                 # Main project Python module (or under `src/`)
│   ├── __init__.py                 # Must contain top-level exports for package in `__all__`
│   ├── __main__.py                 # CLI command for package (if applicable), top-level `click.Group` must be `cli`
│   ├── py.typed                    # Marker that the package ships type information
│   └── ...                         # Other package files (`types.py`, etc.)
├── tests/                          # Tests run with `pytest` or `ape test` (if an Ape project)
│   ├── conftest.py                 # Fixtures needed to run tests
│   ├── functional/                 # Organize functional/unit tests here
│   │   └── test_[component].py     # Test a specific functional component from the package
│   └── integration/                # Organize integration tests here (if there is a CLI or complex integration)
│       └── test_cli.py             # Test a specific functional component from the package
└── docs/                           # Project documentation, if requested (e.g. managed with Sphinx)
    ├── methoddocs/                 # Autodocs for package (add important classes, functions, etc.)
    ├── commands/                   # Autodocs for cli commands (if any)
    ├── userguides/                 # Any specific userguide(s) needed to explain how to use the project
    └── conf.py                     # Sphinx config
```

### Key Files

#### **`pyproject.toml`**

This file is used for maintaining the project's Python package information,
use the [official packaging userguide](https://packaging.python.org/en/latest/guides/writing-pyproject-toml)
for help setting up this file properly.

**Important Notes**

1. We prefer to use `setuptools` as the build backend,
   and `setuptools-scm` to dynamically manage the version of the project using git tags.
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

2. We prefer to use `dependency-groups` ([PEP 735](https://peps.python.org/pep-0735/)) to manage dev-only dependencies:

```toml
...

[dependency-groups]
test = [  # `test` CI jobs use this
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
    "sphinx",  # Documentation generator (add any Sphinx extensions the docs use)
]
dev = [
    "commitlint",  # Check for adherence to conventionalcommits
    "prek",  # Run pre-commit hooks prior to committing
    "pytest-watch",  # Automatic test watcher/runner
    "pytest-xdist",  # Multi-process test runner
    "ipdb",  # Debugger (Must activate with `export PYTHONBREAKPOINT=ipdb.set_trace`)
    {include-group = "test"},
    {include-group = "lint"},
    {include-group = "docs"},
]
```

Use only the standard `test`, `lint`, `docs` and `dev` dependency groups (no extra groups like `style`).

3. Keep `pyproject.toml` tool-agnostic:
   it should work with `pip`, `uv`, or any other standards-compliant installer.
   Do not add `[tool.uv]` settings that change how the project is built or installed.

4. Do not declare or cap a dependency that the package does not import
   just to constrain the requirements of one of its own dependencies.
   For example, Ape's old `numpy<2` cap forced NumPy to build from source on Python 3.13+ and on Windows,
   even though Ape did not import NumPy directly.

#### **`README.md`**

This file is used on Github to display top-level information about project, how it should be used, etc.
It is important that this file have relevant information for downstream users in order to use it correctly.

**Important Notes**

1. It should contain an "Installation" section, which must describe dependencies required to use it
   (e.g. whether it is an Ape Framework plugin or requires another package to be installed).
2. It should contain a "Usage Guide" section, which must describe the basic usage of the top-level exports from the package.
3. If documentation is configured for the project, this can become the "Quickstart Userguide" for the project.

#### **`tests/`**

Test organization is important for the project,
we typically segregate our test suite into "functional" (unit-level) tests and "integration" (system-level) tests.
Doing this makes it easy to run only the relevant tests when developing a new feature.

Every project should have at least one real test.
`pytest` exits with code 5 when it collects no tests, so a test job with an empty suite fails in CI.

#### **`.pre-commit-config.yaml`**

Use [prek](https://prek.j178.dev/) (or `pre-commit`) to run hooks before committing.
In `.pre-commit-config.yaml`, use the upstream hook repos (`pre-commit-hooks`, `ruff-pre-commit`,
`mirrors-mypy`, `mdformat`, `commitlint`), not `repo: local` hooks that shell out to `uv run`.
The hooks should work without uv.

### Typing

Use [PEP 604](https://peps.python.org/pep-0604/) union syntax (`X | Y`, `X | None`)
instead of `typing.Union` and `typing.Optional`,
and built-in generics (`list[str]`, `dict[str, int]`) instead of `typing.List` and `typing.Dict`.
Ship a `py.typed` marker so downstream users get the package's type information.

## Python Versions

Support the **minimum supported Python version** and every newer version that is still supported.

1. Set `requires-python` to the minimum supported Python version (e.g. `requires-python = ">=3.X"`)
2. List each supported version in the `Programming Language :: Python :: 3.X` classifiers
3. Set ruff's `target-version` to the minimum supported version (e.g. `py3X`)
4. Test every supported version in the CI matrix, starting at the minimum supported version
5. Keep all four in sync: when the floor changes, update `requires-python`, the classifiers,
   `target-version`, and the CI matrix together

Each Python version has an end of security support date (see the [Python version status page](https://devguide.python.org/versions/)).
Some time after a version passes that date, drop it as unsupported and raise the minimum supported Python version.

## uv Workflow

Use `uv` to manage environments and run tools:

- `uv sync --group dev` installs the project with all development dependencies
- `uv run --group test pytest` runs the tests
- `uv run --group lint ruff check .` and `uv run --group lint ruff format --check .` lint and check formatting
- `uv run --group lint mypy .` runs the type checker
- `uv build` builds the sdist and wheel

In CI, use `astral-sh/setup-uv` and run tools with `uv run --group <group> ...`.

### Lockfiles

The general advice is to commit `uv.lock` and use it,
especially for applications and other projects that are not shipped as packages.
A committed lockfile makes installs reproducible:
CI, contributors, and deployments all get the same resolved versions,
and dependency updates happen deliberately, through a lockfile update.

Libraries may choose not to commit a lockfile.
Without one, each CI run resolves the newest versions allowed by the dependency constraints,
so a new release of a dependency that breaks the library shows up as a CI failure for the maintainer to handle.
With one, CI stays reproducible but will not notice new dependency releases until the lockfile is updated.
If a library does not commit `uv.lock`, add it to `.gitignore` and do not use `--locked` in CI.

## Continuous Integration

A typical CI setup for a Python project has:

- A lint job (ruff lint, ruff format check, and mdformat)
- A type-check job (mypy)
- A test job that runs the test suite across the supported Python versions (and operating systems, if relevant)
- A check that pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/)

Add `concurrency` with `cancel-in-progress: true` so superseded runs on the same branch or PR are cancelled.

### Pull Request Titles

When PRs are squash-merged, GitHub uses the PR title as the commit header and appends ` (#N)`.
Commit message linters such as commitlint limit the header to 72 characters,
so keep PR titles short enough that the title plus the ` (#N)` suffix fits within 72 characters.

### Workflow Security

**Never use `pull_request_target`** for workflows that check out, build, or run code from a pull request
(nor `workflow_run` or `issue_comment` workflows that act on PR code).
Those triggers run with the base repository's permissions and secrets,
so running untrusted PR code in them can expose the repository.
Use `pull_request` instead, grant only the permissions the workflow needs (e.g. `permissions: contents: read`),
and never set `allow-unsafe-pr-checkout`.

## Publishing and Releases

1. Publish to PyPI with [Trusted Publishing](https://docs.pypi.org/trusted-publishers/) (OIDC) instead of long-lived API tokens
2. Before the first release, configure a trusted publisher on PyPI for the project (or use a temporary publisher),
   naming the GitHub repository, the publish workflow file, and the environment (only if the workflow uses one).
   Until this is set up, the publish job fails
3. Give the publish job `permissions: id-token: write` so it can request the OIDC token
4. Publish from a tagged release, and make sure the version in the tag matches the version being published
