# Manage Python with uv

[uv](https://docs.astral.sh/uv/) is a fast Python package and project manager. It can install Python versions, create virtual environments, resolve dependencies, and maintain a project lockfile. This guide covers two workflows: a standalone environment and a managed project. Use the project workflow when you want dependency metadata and a lockfile; use `uv pip` when you specifically want pip-style commands in an existing environment.

## Install uv on Windows

Install with WinGet:

```powershell
winget install --id=astral-sh.uv -e
```

Close and reopen the terminal, then verify the installation:

```powershell
uv --version
uv help
```

See the [official installation guide](https://docs.astral.sh/uv/getting-started/installation/) for other installation methods and platforms.

## Standalone virtual environment

You do not need a `pyproject.toml` to create an environment. From your project directory, create a `.venv` using the requested Python version:

```powershell
uv python install 3.13
uv venv --python 3.13
.\.venv\Scripts\Activate.ps1
uv pip install requests
```

Replace `3.13` with the version your project requires. On macOS or Linux, activate the environment with `source .venv/bin/activate`. You can also run `uv pip install` without activating by specifying the environment with `--python .venv`.

`uv pip install` installs into an environment but does not add the dependency to a project's `pyproject.toml` or lockfile. For a managed project, use `uv add` instead.

## Managed project

Create a project, move into its directory, add dependencies, and run commands through uv:

```powershell
uv init my-app
cd my-app
uv add requests
uv add --dev pytest
uv run python --version
uv run pytest
```

`uv init` creates project metadata. `uv add` records dependencies in `pyproject.toml` and updates `uv.lock`. `uv run` prepares the project environment before running the command, so manual activation is not required.

Useful project commands:

```powershell
uv add PACKAGE_NAME
uv remove PACKAGE_NAME
uv sync
```

`uv sync` installs the dependencies selected for the project from its lockfile. By default, it removes packages in the project environment that are not part of that selection. Commit `pyproject.toml` and `uv.lock`, but not `.venv`.

To import dependencies from an existing requirements file, run this in an initialized project:

```powershell
uv add -r requirements.txt
```

## Optional dependency groups

Use groups for tools needed only for development or a particular task. For example, add Jupyter packages to a `notebooks` group and run Jupyter with that group enabled:

```powershell
uv add --group notebooks ipykernel jupyter
uv run --group notebooks jupyter notebook
```

The default `dev` group is included in project syncs. For another group, such as `notebooks`, include it with `--group` when syncing or running commands. See the [uv dependency-group documentation](https://docs.astral.sh/uv/concepts/projects/dependencies/) for details.

For a project built with `venv` and pip rather than uv, see [Venv](Venv.md) and [Requirements](Requirements.md).
```