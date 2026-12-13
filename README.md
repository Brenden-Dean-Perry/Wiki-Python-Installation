# Wiki-Python-Installation
A wiki to document Python installation and environment management.

## Table of Contents
- [Introduction](#introduction)
- [Installation](#installation)
- [Environment Management Overview](#environment-management-overview)

## Introduction
This wiki provides guidance on installing Python and managing Python environments. 

It covers various installation methods, environment management options, and best practices for maintaining isolated project dependencies.

## Installation
Below are the recommended steps for installing Python on your system.

Note: You can install more than one version of Python on your system. For example, you can have Python 3.11 and Python 3.12 installed at the same time.

To install python, follow these steps:
1. Visit the official Python website at [https://www.python.org/downloads/](https://www.python.org/downloads/).
2. Download the latest stable version of Python for your operating system (Windows, macOS, or Linux).
3. Run the installer and follow the installation instructions. Make sure to check the option to add Python to your system PATH during installation.

	See image below for an example of the installation process on Windows.

![Python Installation on Windows](./Assets/Python-Installation.png)

4. Choose custom installation or when prompted, make sure you add python to your path variables and you select add python launcher. 
Also, make sure pip is installed by default. However, you can always install pip yourself after if you need to.


### Recommended Python Version
At the time of writing, I recommend installing Python 3.13.

Although there are newer versions of Python available, I recommend using Python 3.13 for most users. It is a stable release with many new features and improvements over previous versions.
It is also widely supported by third-party libraries and frameworks, making it a good choice for most projects.
I have found that the latest versions of Python can sometimes introduce compatibility issues with certain libraries or frameworks, so using a slightly older version like Python 3.13 can help avoid these problems.

As libraries and frameworks are updated to support newer versions of Python, you can consider upgrading to a newer version in the future.

## Environment Management Overview

Virtual environments are generally recommended for most Python projects, as they provide isolation and prevent dependency conflicts.

There are several options for managing Python virtual environments:
1. **Venv Virtual Environments**: Use `venv` or `virtualenv` to create isolated Python environments for different projects.
2. **UV**: Use `uv` (Universal Virtual Environment) for managing multiple Python versions and environments easily.
3. **Conda Environments**: Use Anaconda or Miniconda to manage Python versions and packages in isolated environments.
4. **Docker Containers**: Use Docker to create containerized environments that include Python and all necessary dependencies.
5. **System Python**: Use the system-installed Python version, but be cautious about package conflicts and version management.

Note: Each option has its own advantages and use cases, so choose the one that best fits your workflow and project requirements.

In order of preference, here are the recommended options for managing Python environments:
- (Tied) **Venv Virtual Environments**: Recommended for most users due to their simplicity and effectiveness in isolating project dependencies.
- (Tied) **UV**: A good option for users who need to manage multiple Python versions and environments easily. UV is extremely fast and lightweight (written in Rust), making it a great choice for developers who want to quickly switch between different Python versions and environments.
- **Conda Environments**: Particularly useful for data science and machine learning projects, as it simplifies package management and includes many scientific libraries out of the box. However, it can be heavier than virtual environments and package resolution can be slower especially for larger environments. <u>I currently do not recommend Conda for most users. It is easy to get started but personally I have found the package resolution will often get hung indefinitely especially on corporate networks. It is not worth the hassle.</u>
- **Docker Containers**: Ideal for creating reproducible environments that can be shared across different systems. However, it requires knowledge of Docker and may introduce additional complexity for simple projects. <u>Would not recommend for most users unless they are already familiar with Docker or need to deploy applications in containerized environments.</u>
- **System Python**: Generally not recommended for managing project dependencies, as it can lead to conflicts and difficulties in maintaining consistent environments across different systems. <u>Packages installed system-wide can interfere with each other. Use only when necessary.</u>

In summary, my two recommended options for managing Python environments are venv and uv.