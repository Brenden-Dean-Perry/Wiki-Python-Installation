# Custom Python Packages

Custom Python packages are a way to organize and reuse code across multiple projects. This guide explains how to create a custom Python package, install it in a virtual environment, and use it in your projects.

## Create Package
1. Create a git repository where all files will be stored. In this case, the repo is called: “PythonLibrary.”
2. Create a directory called `src` which is the root source files to be loaded.
3. Create a directory under `src` which has the name of your library. In this case, I wanted my library to be called `MetaKit`.
4. Create a file, `__init__.py` and place it in the main library directory. In this case, under the `MetaKit` directory. The `__init__.py` file is executed when the folder is initially imported. For example:

![Package Init](../Assets/CustomPackage/CustomPackageInit.png)

See the results after import below:

![Package Import](../Assets/CustomPackage/CustomPackageImport.png)

(This file is helpful if you want functions or modules imported directly on initialization rather than requiring users to import functionality themselves.)

5. The last step is to create a `pyproject.toml` file. This is where the package meta data is stored and loaded. (Note: whenever you roll out a new version of your package you must increment the version number or when you try to re-install a package it will not update the package since it will already think you are working with the correct version. Incrementing the version will allow updates to flow through to clients that download the package.)

![Package PyProject](../Assets/CustomPackage/CustomPackageToml.png)

6. Save all updates and push to update your GitHub repository.

7. Now if you want your projects to use this package in another project you just need to install it.

## Install Package from GitHub Project
1. Install the package using pip as shown below:
``` powershell
pip install git+<<Your git URL.git>>

# For example:
pip install git+https://github.com/username/repository_name.git
```
2. Import the module or class you want to use and use it!

![Package Import](../Assets/CustomPackage/CustomPackageUsage.png)