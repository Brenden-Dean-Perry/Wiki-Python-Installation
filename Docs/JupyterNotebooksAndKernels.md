# Use Jupyter notebooks and kernels

A Jupyter kernel is the Python process that runs notebook cells. Install the notebook application and `ipykernel` in the project environment, then register that environment as a kernel.

## Install Jupyter in the project environment

Create and activate a [virtual environment](Venv.md), then install the packages:

```powershell
python -m pip install ipykernel jupyter
```

This installs the classic Jupyter Notebook application. To use JupyterLab instead, install `jupyterlab` in place of `jupyter`:

```powershell
python -m pip install ipykernel jupyterlab
```

If your organization requires a proxy or private package index, see [Proxy](Proxy.md) and use the settings supplied by your IT team.

## Register the environment as a kernel

With the project environment active, run:

```powershell
python -m ipykernel install --user --name my-project --display-name "Python (my-project)"
```

Use a unique, simple value for `--name`; `--display-name` is the friendly name shown in the notebook's kernel menu. The command registers the Python interpreter that ran it. Select **Python (my-project)** from the notebook's kernel menu.

Launch the notebook application from the same activated environment:

```powershell
jupyter notebook
```

If you installed JupyterLab instead, run `jupyter lab`.

On Windows, per-user kernel specifications are usually stored under `%APPDATA%\jupyter\kernels`. The location can vary by operating system and Jupyter configuration.

## Troubleshoot kernels

- Run `jupyter kernelspec list` to see registered kernels.
- If you recreate or move the environment, register it again; a kernel specification points to the environment's interpreter path.
- To remove an obsolete registration, run `jupyter kernelspec uninstall my-project`, then register it again from the active environment.
- Do not share or move the `.venv` directory. Share the project dependency file and recreate the environment on each machine; see [Requirements](Requirements.md).