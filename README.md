# Python Installation and Environment Guide

A practical guide to installing Python, running code, and managing project dependencies. The command examples primarily use Windows PowerShell; platform-specific alternatives are noted where they differ.

## Choose a Python version

Use the Python version required by your project or its dependencies. If there is no requirement, choose a currently supported stable release and check that the libraries you need support it. Avoid relying on a version recommendation in a guide that may become outdated.

## Choose an environment workflow

- **`venv`** is included with Python and is a straightforward choice for creating an isolated environment for one project.
- **uv** can install Python versions and manage project dependencies, environments, and lockfiles from one command-line tool.
- **Conda** can be useful when a project depends on non-Python packages or a scientific-computing stack.
- **Containers** are useful when you need to reproduce an entire runtime or deploy an application consistently; they may be more setup than a small project needs.

For most projects, create a separate environment and install project packages there rather than into a shared/system Python installation. Do not commit the environment directory to version control; recreate it from the project's dependency information instead.

## Guides

- [Install Python](Docs/Python-Installation.md)
- [Run Python code](Docs/Using-Python.md)
- [Create and use a `venv`](Docs/Venv.md)
- [Record and recreate dependencies](Docs/Requirements.md)
- [Create and install a custom Python package](Docs/CustomPythonPackages.md)
- [Python packaging in depth: build, verify, publish, and install](Docs/Packaging.md)
- [Install packages behind a corporate proxy](Docs/Proxy.md)
- [Use uv](Docs/UV.md)
- [Use Jupyter notebooks and kernels](Docs/JupyterNotebooksAndKernels.md)
