# UV
UV is a third-party tool that allows you to manage multiple Python versions and virtual environments easily. It provides a simple command-line interface for creating, activating, and managing virtual environments or projects, making it a convenient option for developers who need to work with different Python versions.

Uv is built specifically for Python project management, acting as an all-in-one tool that can replace pip, pip-tools, virtualenv, pyenv, poetry, and twine. 

## Installing UV
1. Install UV using power shell by running the following command:
``` powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

This command downloads and executes the UV installation script from the official UV website. It will install UV on your system, allowing you to use it for managing Python environments.

2. Once installed you can verify that UV has been installed correctly by running the following command:
``` powershell
uv --version
```

You can get a list of all the commands available to you by running:
``` powershell
uv help
```

### Virtual Environment Management

You don't need a pyproject.toml or lockfile to make an environment:
- Create a .venv folder. Note: this is the default name for a virtual environment folder. You can change it to whatever you want, but it is recommended to use .venv as the folder name for consistency.
```powershell
uv venv
```

- Example for creating a named environment: 
```powershell
uv venv my-env
```

- You can also pick a Python version: 
```powershell
uv venv --python 3.13
```

- Activating your virtual environment:
	- macOS/Linux: source .venv/bin/activate
	- Windows: .venv\Scripts\activate
	

### Project Management
UV can also manage projects, which are directories that contain a Python environment and a set of dependencies. You can create a new project using the following command:
``` powershell
uv init PROJECT_NAME
```
Where the PROJECT_NAME is the name you want to give your project. 

For example, if you want to create a project called `my-app`, you would run:
```powershell
uv init my-app		# creates a new project folder called my-app
cd my-app		# change into the project folder
uv add requests pytest  # installs requests and pytest into the project environment
uv run pytest		# runs pytest in the project environment
```

### UV Package Management

You can install packages into your project environment using pip with uv:
```powershell
uv pip install PACKAGE_NAME
```
Where the PACKAGE_NAME is the name of the package you want to install. For example, if you want to install the `requests` package, you would run:
```powershell
uv pip install requests
```

Or you can add packages to your project environment using uv. You can install packages using the following command:
```powershell
uv add PACKAGE_NAME
```

Where the PACKAGE_NAME is the name of the package you want to install. For example, if you want to install the `requests` package, you would run:
```powershell
uv add requests
```

You can remove packages from the project environment using the following command:
```powershell
uv remove PACKAGE_NAME
```

Where the PACKAGE_NAME is the name of the package you want to remove. For example, if you want to remove the `requests` package from your project environment, you would run:
```powershell
uv remove requests
```

You can also use the sync command to synchronize your project environment. This will install any missing packages and remove any packages that are not present in your dependencies:
```powershell
uv sync
```

You can also add packages from a requirements.txt file using the following command:
```powershell
uv add -r requirements.txt
```

You can create new dependency groups using the following command:
```powershell
uv group create GROUP_NAME
```

Where the GROUP_NAME is the name of the dependency group you want to create. For example, if you want to create a dependency group called `dev`, you would run:
```powershell
uv group create dev
```

This is useful for organizing your dependencies into different groups, such as development dependencies, testing dependencies, or production dependencies.
You may want to separate production dependencies from development dependencies. For example, you may want to install testing packages like pytest and coverage in a development group, but not in your production environment. This allows you to keep your production environment clean and free of unnecessary packages.

Say you want jypter notebook and ipykernel installed in a development group, but not in your production environment. You would run:
```powershell
uv group create dev
uv group add dev jupyter ipykernel
```

You can also do this in one command by running:
```powershell
uv add -g dev jupyter ipykernel
```

Then, when you want to install the development dependencies, you would run:
```powershell
uv add -g dev
```