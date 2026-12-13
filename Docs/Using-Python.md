# Run Python code

You can run Python scripts from a terminal, use the interactive interpreter for short experiments, or work in an editor or notebook. For project work, first select the project's [virtual environment](Venv.md) so the code uses its dependencies.

## Run a script

On Windows, the Python launcher runs a script with its default Python version:

```powershell
py script.py
```

If the correct environment is activated, you can use `python script.py`. On macOS and Linux, the command is commonly `python3 script.py` (or `python` inside an activated environment).

## Use the interactive interpreter

Start the interpreter with `py` on Windows or `python3` on macOS/Linux:

```powershell
py
```

Type Python statements at the `>>>` prompt. Enter `exit()` to leave the interpreter.

![Python Interactive Mode](../Assets/Python-Interactive-Mode.png)

![Python Interactive Mode Result](../Assets/Python-Interactive-Mode-Result.png)

The interactive interpreter is useful for trying small expressions; for longer work, save code in a `.py` file or use an editor.

## Choose an editor or notebook

Common options include:

- **Visual Studio Code** or **PyCharm** for editing, debugging, and navigating projects.
- **Jupyter Notebook** or **JupyterLab** for interactive notebooks that combine code, output, visualizations, and explanatory text. See [Jupyter notebooks and kernels](JupyterNotebooksAndKernels.md).

Choose the tool that fits your project; all should use the same project environment and Python interpreter.