# Venv Environment Management
I will demonstrate two ways to manage Python environments. The first is using `venv` and the second is using `uv`.

## Table of Contents
- [Venv Virtual Environments](#venv-virtual-environments)
- [UV Virtual Environments](#uv-virtual-environments)

## Venv Virtual Environments
Venv is a built-in module in Python that allows you to create isolated virtual environments for your projects. Each virtual environment has its own Python interpreter and can have its own set of installed packages, which helps prevent conflicts between dependencies.

1. Use your command prompt, navigate to the location where you would like your virtual environment (directories) to be created. I recommend putting them somewhere that is easy and accessible. Below is an example of where I store my environment directories.

Navigate to the location where you want to create your virtual environment using the `cd` command. For example, if you want to create your virtual environment in a folder called `Environments` on your desktop, you would use the following command:
``` powershell
cd C:\Users\brend\Desktop\Environments
```

2. Now that your terminal is pointed to the location where you want your virtual environments created, it is time to create your first python environment! To proceed, run:

``` powershell
py -m venv DESIRED_NAME_OF_YOUR_ENVIRONMENT
```
Where the DESIRED_NAME_OF_YOUR_ENVIRONMENT is the name you want to give your virtual environment. For example, if you want to create a virtual environment called `myenv`, you would run:

``` powershell
py -m venv myenv
```

By default, python will create an environment using the default python version you install on your system.

Alternatively, you can run:

``` powershell
py -DESIRED_VERSION_OF_PYTHON -m venv DESIRED_NAME_OF_YOUR_ENVIRONMENT
```
Where the DESIRED_VERSION_OF_PYTHON would be 3.13 or 3.14 (for example). This will setup the environment using this targeted version assuming it is installed on your PC already. If it is not installed you will need to download that version of python as we discussed above.

For example, if you want to create a virtual environment called `myenv` using Python 3.13, you would run:
``` powershell
py -3.13 -m venv myenv
```

To see which versions of python you have installed on your system, you can run the following command:
``` powershell
py -0
```

![Python Versions](../Assets/Python-Versions.png)


3. After running the command, you can check if the virtual environment has been created by listing the directory names in the current directory. You will see that, i created a environment called `myenv` and a new folder was created in that location. (You can list the contents of a directory by running:

``` powershell
ls
```


### Package Installation

1. Now we have an environment. We will want to add packages to this environment. First we need to change the context of our terminal and activate the environment we want to install the packages in. To do this, we run the following command from within the folder containing the virtual environments:

``` powershell
.\NAME_OF_YOUR_ENVIRONMENT\Scripts\Activate.ps1
```
Where the NAME_OF_YOUR_ENVIRONMENT is the name of the virtual environment you want to activate. For example, if you want to activate the `myenv` virtual environment, you would run:
``` powershell
.\myenv\Scripts\Activate.ps1
```

Note: if you are using CMD then you need to use the activate.bat script.

In summary, this will run the activate.bat file in your environment directory to activate the virtual environment within your terminal. For example:

![Activate Environment](../Assets/Activating-Venv.png)

Once you run this, you will see that your environment has been activated as denoted by the “(ENIVRONMENT_NAME).”

Note: to deactivate the environment (to go back), run:
``` powershell
deactivate
```
![Deactivate Environment](../Assets/Deactivating-Venv.png)

2. To view the packages installed in your current environment, you can run:


``` powershell
pip list
```

![Packages Installed](../Assets/Pip-list.png)

You will notice that we only have one package installed by default at this stage.

3. To install new packages, we can run:

``` powershell
pip install PACKAGE_NAME --proxy=http://my-company-proxy.com:8080
```

(Note: Company firewalls may block package downloads by default. Therefore, we have to route the package downloads through a proxy path shown above. Companies often have a server setup for this very purpose, but we must route the requests though that server. “:8080” is the port number that they have open on that server listening for requests.)

![Installing Packages](../Assets/Installing-Packages.png)

4. Now if we run pip list to see what packages are installed in this environment, we see:

Notice there is more than just “pip” and “requests.” That is because requests had other packages that it depends on to function. Therefore, pip installed those other dependencies as well.
![Packages Installed](../Assets/After-Installing-Packages.png)

Also, if you go into your directory virtual environment, you will see that the packages for this environment are downloaded and saved in …Lib\site-packages\.

#### Warning!
If you really wanted you could install packages to your global installation of python rather than to each virtual environment. This allows the package to be automatically shared within new environments. This may sound like a good idea, but you should avoid this since package conflicts can happen. Yes, it’s sort of annoying to install the same packages over and over again, but it is better than one rouge package from giving you compatibility errors across your environments. It can be a pain to fix. So just don’t do it! I am going to show you how to bulk load packages quicker below.

## UV Virtual Environments
UV is a third-party tool that allows you to manage multiple Python versions and virtual environments easily. It provides a simple command-line interface for creating, activating, and managing virtual environments, making it a convenient option for developers who need to work with different Python versions.

UV acts as a replacement for venv and virtualenv, providing a more streamlined experience for managing Python environments. 
