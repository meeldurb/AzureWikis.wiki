# Installing the Databricks CLI
-------
## Introduction
This document explains how you can check whether you already have installed the Databricks CLI on your Windows Powershell and if not, how to install it.

## Prequisites
- Have Azure CLI installed. To check this run `az login` on your _Windows Powershell_. If this does not work, find the documentation on how to install Azure CLI in my other wikis.
- Make sure you have installed **python3**, you could check it by running `python` in your _Windows command prompt_. If your version of python does not show on the command line, find the document on correctly installing python [here](https://dev.azure.com/hsodatascience/Best%20practices%20data%20science/_wiki/wikis/Best-practices-data-science.wiki/9/Install-Python-Pip). 
- Install the latest version of `pip` by running `python -m pip install --upgrade pip` in the _Windows Powershell_ or your _command prompt_. Check if the installation was successful by running `python -m pip --version` in your _command prompt_. If this doesn't work, go to my other wikis to find explanation on how to install pip and python


## Checking if databricks is installed
1. First login to Azure from your Windows Powershell run `az login`
2. You will be redirected to your browser where you need to login with your Azure credentials
3. Run `databricks` on your _Windows Powershell_, if you get an error or nothing happens, read further on how to install the Databricks CLI.

## Installing the Databricks CLI
1. Run `python -m pip install databricks-cli` in your _Windows Powershell_
2. If this doesn't work, try opening your _Windows Powershell_ as administrator
