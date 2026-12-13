# Save and recreate project dependencies

A virtual environment isolates a project's installed packages, but it is a local directory tied to a Python installation and machine. Share the dependency information and recreate the environment on each machine instead of sharing the environment directory.

## Export dependencies with pip

Activate the project's virtual environment first, then run:

```powershell
python -m pip freeze > requirements.txt
```

Using `python -m pip` helps ensure pip belongs to the active interpreter.

![Requirements.txt](../Assets/Requirements-Saved.png)

The file records the installed package versions, including transitive dependencies. It is a practical snapshot, but it can include packages that the project does not actually need and may contain platform-specific packages. For a maintained project, list the direct dependencies deliberately or use a project manager and lockfile such as uv's `pyproject.toml` and `uv.lock`.

![Requirements.txt](../Assets/Requirements-txt.png)

## Recreate an environment

From the directory containing `requirements.txt`, create and activate a fresh environment, then install the listed packages:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Replace `3.13` with a Python version supported by the project. If PowerShell blocks activation, use the environment's interpreter directly instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

If your organization requires a package index or proxy, use the configuration and address provided by your IT team; do not copy a sample proxy address literally. See [Venv](Venv.md) for environment setup details.

## Why not share the virtual environment folder?

A virtual environment contains paths and interpreter files tied to its original location and machine, so copying or moving it is not a reliable way to reproduce it. Keep `.venv` out of source control and let each person recreate it from the dependency file.