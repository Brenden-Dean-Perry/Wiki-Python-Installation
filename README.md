# Wiki-Python-Installation
A wiki to document Python installation and environment management.

## Table of Contents
- [Introduction](#introduction)
- [Recommended Python Version](#recommended-python-version)
- [Environment Management Overview](#environment-management-overview)
- [Installation Instructions](#installation-instructions)
- [Environment Management Instructions](#environment-management-instructions)

## Introduction
This wiki provides guidance on installing Python and managing Python environments. 

It covers various installation methods, environment management options, and best practices for maintaining isolated project dependencies.

### Recommended Python Version
At the time of writing, I recommend installing Python 3.13.

Although there are newer versions of Python available, I recommend using Python 3.13 for most users. It is a stable release with many new features and improvements over previous versions.
It is also widely supported by third-party libraries and frameworks, making it a good choice for most projects.
I have found that the latest versions of Python can sometimes introduce compatibility issues with certain libraries or frameworks, so using a slightly older version like Python 3.13 can help avoid these problems.

As libraries and frameworks are updated to support newer versions of Python, you can consider upgrading to a newer version in the future.

## Virtual Environments
A virtual environment is a self-contained directory that contains a Python installation for a particular version of Python, plus a number of additional packages. It allows you to create isolated environments for different projects, preventing conflicts between dependencies.

Virtual environments are generally recommended for most Python projects, as they provide isolation and prevent dependency conflicts.

Virtual environments are not unique to Python. Many programming languages have similar concepts, such as Ruby's RVM or Node.js's nvm.

### Environment Management Overview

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

## Installation Instructions
See the [Python Installation](Docs/Python-Installation.md) page for detailed instructions on installing Python on your system.

## Environment Management Instructions
See the [Environment Management](Docs/Environment-Management.md) page for detailed instructions on managing Python environments using venv, uv, Conda, Docker, or system Python.