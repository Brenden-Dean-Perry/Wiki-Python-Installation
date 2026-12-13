# Adding Jupyter Notebooks & Creating Kernels (Required for Jupyter Notebooks)
One common thing you will likely want is the ability to run Jupyter notebooks. (Notebooks allow users to execute codes in blocks and show data and visualizations each step along the way.) 

In order to assess this functionality you will need to install:


``` powershell
pip install ipykernel jupyter
```
Note: If you are behind a corporate firewall, you may need to use the following command instead:
``` powershell
pip install ipykernel jupyter --proxy=http://your-corporate-proxy.com:8080
```

After that has been successfully installed. We need to register a kernel that enables code execution within the notebook. 

To register the kernel, run the following command with the 2 required properties updated. For example:

```powershell
python -m ipykernel install --user --name=MY_ENVIRONMENT_NAME --display-name "MY CUSTOM DISPLAY NAME"
```
Where the MY_ENVIRONMENT_NAME is the name of your virtual environment and the MY CUSTOM DISPLAY NAME is the name you want to display in Jupyter Notebook for this kernel. For example, if you want to register a kernel for the `myenv` virtual environment with the display name "My Custom Environment", you would run:
```powershell
python -m ipykernel install --user --name=myenv --display-name "My Custom Environment"
```

This creates a new kernel found here to be used during execution: C:\Users\bperry\AppData\Roaming\jupyter\kernels\

## Troubleshooting Jupyter Kernels
- If kernels are corrupted or fail to start, you might want to consider deleting the respective folder in this folder location and rebuild a fresh Jupyter kernel to fix the issue.
- Kernels have a JSON config file that stores a reference to where the virtual environment is stored. So if you move your folders it may corrupt you kernels and require you to rebuild them per above. Not a huge deal but its annoying so its best to avoid it. This is also the problem with sharing virtual environment folders with other. Its better for them to use the requirements file to build the environment locally than rely on one built by someone else. More on this later.