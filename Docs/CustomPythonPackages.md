# Create and install a custom Python package

A package lets you organize code and reuse it across projects. This guide shows a basic `src`-layout package, how to make it installable, and how to install it from a GitHub repository. Install it into a [virtual environment](Venv.md) rather than shared or system Python.

For the full lifecycle — the three names a project carries, how to inspect a built wheel, build backends, publishing, private indexes and authentication, and troubleshooting by symptom — see [Python packaging in depth](Packaging.md).

## Create the package

Create a GitHub repository with this layout:

```text
PythonLibrary/
├── pyproject.toml
└── src/
    └── metakit/
        └── __init__.py
```

The directory under `src` is the importable package name. Use `__init__.py` to mark it as a regular package and, if useful, re-export selected functions or classes so callers can import them from `metakit`. Python executes this file when the package is imported; keep import-time work lightweight.

![Example package initialization](../Assets/CustomPackage/CustomPackageInit.png)

![Importing the package](../Assets/CustomPackage/CustomPackageImport.png)

Add a `pyproject.toml` at the repository root so build tools know how to build and install the package. For example, this uses setuptools:

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "metakit"
version = "0.1.0"
description = "Reusable utilities for Python projects"
requires-python = ">=3.13"

[tool.setuptools.packages.find]
where = ["src"]
```

Change the description, supported Python version, and package version to match your project. The distribution name (`metakit`) is what pip installs; the import name comes from the package directory under `src`.

![Example pyproject.toml](../Assets/CustomPackage/CustomPackageToml.png)

Commit and push the files to GitHub. Make sure Git is installed on the computer where you install the package.

## Install from GitHub Repo

Activate the virtual environment for the project that will use the package, then install from the repository URL:

```powershell
python -m pip install "git+https://github.com/username/repository.git"
```

Replace `username/repository` with the repository's owner and name. The repository must contain the `pyproject.toml` at its root. To install from a particular branch, tag, or commit, append `@ref` before the closing quote, for example `...repository.git@main`.

To update a Git-installed package after pushing changes, run:

```powershell
python -m pip install --upgrade --force-reinstall "git+https://github.com/username/repository.git"
```

A Git URL installs the code at the selected ref; changing the package version is useful for tracking releases, but is not what selects a newer Git commit.

To install from a published release asset instead of the repository, fetch the latest release, or install from a private repository with a personal access token, see [Python packaging in depth](Packaging.md).

Import the package in Python using its package directory name, for example:

```python
import metakit
```

![Using the installed package](../Assets/CustomPackage/CustomPackageUsage.png)
