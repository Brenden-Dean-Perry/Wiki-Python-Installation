# Install Python

These instructions focus on Windows because the screenshots show the Windows installer. You can install more than one Python version side by side; use the version required by your project when creating its environment.

## Install with the Windows installer

1. Download a supported release from the [official Python downloads page](https://www.python.org/downloads/).
2. Run the installer. Follow its prompts and make sure the Python launcher (`py`) and pip are installed. Adding Python to `PATH` is optional when using the launcher, but can make the `python` command available in a terminal.

   ![Python Installation on Windows](../Assets/Python-Installation.png)

   ![Python Installation Optional Features](../Assets/Python-Installation-Optional-Features.png)

3. Choose an all-users or per-user installation. An all-users installation may require administrator privileges.

   ![Python Installation Advanced Features](../Assets/Python-Installation-Advanced-Options.png)

4. Open a new PowerShell window and verify the installation:

   ```powershell
   py --version
   py -0p
   ```

   `py --version` reports the launcher's default Python version. `py -0p` lists installed Python versions and their paths. If you also added Python to `PATH`, you can check `python --version`.

For other operating systems and current installer options, follow the instructions linked from the [official downloads page](https://www.python.org/downloads/).

## Install Python with uv

If [uv](https://docs.astral.sh/uv/getting-started/installation/) is installed, it can download and manage Python versions independently of the standard installer:

```powershell
uv python install 3.13
uv python list
```

Replace `3.13` with the version your project needs. You can install multiple versions by listing them in one command:

```powershell
uv python install 3.13 3.14
```

To record a Python version for the current project, run this from the project directory:

```powershell
uv python pin 3.13
```

This writes a `.python-version` file in the current directory; it does not change a system-wide default. See [the uv guide](UV.md) for installation and project workflow details.