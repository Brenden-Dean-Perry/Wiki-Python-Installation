# Python Installation
Below are the recommended steps for installing Python on your system.

Note: You can install more than one version of Python on your system. For example, you can have Python 3.11 and Python 3.12 installed at the same time.

## Standard Installation
To install python, follow these steps:
1. Visit the official Python website at [https://www.python.org/downloads/](https://www.python.org/downloads/).
2. Download the latest stable version of Python for your operating system (Windows, macOS, or Linux).
3. Run the installer and follow the installation instructions. Make sure to check the option to add Python to your system PATH during installation.
	<u>Adding to your system PATH allows you to run Python from the command line without specifying the full path to the Python executable.</u>
	See image below for an example of the installation process on Windows.

![Python Installation on Windows](../Assets/Python-Installation.png)

4. Choose custom installation or when prompted, make sure you add python to your path variables and you select add python launcher. 
Also, make sure pip is installed by default. However, you can always install pip yourself after if you need to.

![Python Installation Optional Features](../Assets/Python-Installation-Optional-Features.png)
<u>Adding py launcher to your path variables allows you to use the `py` command in the command prompt to easily switch between different Python versions installed on your system.</u>

5. Advanced options: You can choose to install Python for all users or just for your user account. Installing for all users requires administrative privileges, while installing for your user account does not.

![Python Installation Advanced Features](../Assets/Python-Installation-Advanced-Options.png)

<u>Note:</u> If you are installing a new version of python (while you already have python installed) then you do not need to add pylauncher again or add python to your environment path since your path variable is likely already pointed to a version of the python code interpreter (python.exe). However, if you wanted to change your PC default version then you probably want to update the file path in your environment variable configuration.


6. After installing, verify that python has been installed and has been added to your command prompt path variables but entering the following commands in your terminal:

``` powershell
python --version
```
Or if you correctly, added the launcher during installation:

``` powershell
py –version
```

This should return the version of Python that you installed. If you see an error message, it means that Python was not added to your system PATH correctly.

## Python Installation using UV
We can also install python using uv.

```powershell
uv python install 3.13
```

Multiple versions of python can be installed at once.
``` powershell
uv python install 3.13 3.14
```

List all the versions of python installed on your system using uv:
``` powershell
uv python list
```

Pin a specific version of python to your system using uv:
``` powershell
uv python pin 3.13 
```
Creates .python-version file in current directory