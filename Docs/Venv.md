# Create a virtual environment with `venv`

Python's built-in `venv` module creates an isolated environment for a project. Install project packages in this environment rather than in a shared Python installation.

## Create the environment

Open PowerShell in your project directory and create a local `.venv` folder. Choose the Python version required by your project; this example uses Python 3.13:

```powershell
py -3.13 -m venv .venv
```

To see Python versions installed through the Windows launcher, run `py -0p`. If the requested version is not installed, install it first; see [Install Python](Python-Installation.md).

![Python Versions](../Assets/Python-Versions.png)

A project-local `.venv` is easy to find and is recognized by many editors. Do not commit it to source control; it can be recreated from the project's requirements. See [Save and recreate dependencies](Requirements.md).

## Activate the environment

In PowerShell, run:

```powershell
.\.venv\Scripts\Activate.ps1
```

In Command Prompt, run:

```bat
.venv\Scripts\activate.bat
```

On macOS or Linux, run:

```bash
source .venv/bin/activate
```

When activation succeeds, the environment name usually appears at the start of your terminal prompt.

![Activate Environment](../Assets/Activating-Venv.png)

Activation is optional: run the virtual environment's Python executable directly instead of activating it. If PowerShell prevents the activation script from running, consult [Python's venv documentation](https://docs.python.org/3/library/venv.html#how-venvs-work) for the execution-policy details, or use the interpreter directly.

To leave an activated environment, run:

```powershell
deactivate
```

![Deactivate Environment](../Assets/Deactivating-Venv.png)

## Install and inspect packages

With the environment active, check which Python is being used and list its packages:

```powershell
python --version
python -m pip list
```

![Packages Installed](../Assets/Pip-list.png)

Install a package with:

```powershell
python -m pip install requests
```

If your organization requires a proxy or private package index, see [Proxy](Proxy.md) for configuration and troubleshooting guidance.

![Installing Packages](../Assets/Installing-Packages.png)

Running `python -m pip list` again shows `requests` and its dependencies. Packages are installed into the environment's `Lib\site-packages` directory on Windows (`lib\pythonX.Y\site-packages` on macOS and Linux).

![Packages Installed](../Assets/After-Installing-Packages.png)

For a shareable dependency list, see [Requirements](Requirements.md).
