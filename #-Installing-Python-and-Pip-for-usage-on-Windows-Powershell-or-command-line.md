
# Installing Python and Pip for usage on Windows Powershell or command line

-------

## Introduction

This document explains how you to successfully install python and pipe for usage on _Windows powershell_ or _Windows command prompt_.

##Check if python is installed

- To check whether you have already installed _Python_, you can run `python` or `python --version` in your windows _command prompt_.

- It is successfully installed when you see a prompt `>>>` or the version appearing. Get out of python on the command line with exit()

- If you receive a message like: `Python is not recognized as an internal or external command, operable program or batch file.`

_Python_ is either not installed or the system variable path has not been set properly.

- You will need to either launch _Python_ from the folder in which it is installed or adjust your system variables to allow _Python_ to be launched from any location.

## Install python

1. Download it here: [https://www.python.org/downloads/](https://www.python.org/downloads/)

2. It will automatically install, if not, open the .exe file from where you downloaded the file

3. To check whether installation was successful by running `python` or `python --version` in your _Windows command prompt_.

4. It is successfully installed when you see a prompt `>>>` or the version appearing. Get out of python on the command line with `exit()`.

5. If this does not work, it could be possible _Python_ is not in your PATH variable yet.

## Add python to system variables

- To find where the python.exe is located, run `where python3` on your _Windows command prompt_.

- Follow the steps in [this tutorial](https://datatofish.com/add-python-to-windows-path/) to add _Python_ to your windows path

- It could also be that _Python_ will open in your Microsoft app store, if that's the case you will need to change the application execution aliases. Link to instructions can be found [here](https://superuser.com/questions/1437590/typing-python-on-windows-10-version-1903-command-prompt-opens-microsoft-stor)

-   If you get the ‘python’ is not recognized as an internal or external command, operable program or batch file. error, there is something wrong with your Path variable.
-   Note also that you will have to reopen all command prompt windows in order for changes to the Path variable take effect.

## Install pip

- Make sure you have the latest version of _Pip_ by running `python -m pip install --upgrade pip` in _Windows Powershell_

- Check if the installation was successful by running `python -m pip --version` in your _Windows command prompt_

> Written with [StackEdit](https://stackedit.io/).