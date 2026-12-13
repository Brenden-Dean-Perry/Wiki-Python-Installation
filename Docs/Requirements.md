# Virtual environment requirements
Virtual environments are a great way to isolate your project dependencies and ensure that your code runs consistently across different systems. However, when you want to share your code with others or deploy it to a different environment, you need to make sure that they have the same packages and versions installed.

## Saving your virtual environment requirements
Remember that in order to run code that someone else writes, you need to have a compatible version of python and all the packages they have on their system. That may sound like a nightmare, but we have virtual environments!

Since virtual environments are just folders. You may be tempted to share your virtual environment folder with someone else so you both can be assured that you both can execute the code. That can work, however, there is a more practical approach.

Once you build and environment, download packages, write some code, and want to share it with someone. You can export all your package information into a text file by doing:

``` powershell
pip freeze > requirements.txt
```

After creating the file, we can see that it has be created by “ls” (listing) the items in this location. You can see that “requirements.txt” has been created!

![Requirements.txt](../Assets/Requirements-Saved.png)

Opening that file we see what we did. We created a file with the required packages and their versions. If the packages and versions worked and were compatible for us, then they should be compatible and work for others!

![Requirements.txt](../Assets/Requirements-txt.png)

## Re-creating the environment from requirements.txt
Now that we have created this file and stored all our packages and versions, someone else can easily build an equivalent environment on their system by doing the following:

1. Make sure they have python install.
2. Have them create a virtual environment and activate it.
3. Then give them your requirements file and have them navigate to their virtual environment in terminal. For example:
4. And then have them, run the following command in order to bulk install the packages. Once complete, their will have an equivalent environment setup on their system ready to go!

```powershell
pip install -r requirements.txt --proxy=http://my-company-proxy.com:8080
```

### Why is this more practical than sharing the virtual environment directory?
If you are executing code from your command line or you are using a system that relies on python being configured in your path variables, but you are only pointed to some folder that someone else gave you. Your terminal will not know about it since the environment is not registered in your system by default. There are ways to force a virtual environment directory to get registered. But I am not going to cover this. It generally better to have them build an environment anew to ensure it works