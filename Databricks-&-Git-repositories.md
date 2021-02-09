# Committing a Git repository from Azure Databricks
-------
## Introduction
 This document explains how you can export a directory from Azure Databricks and commit it to a git repository.

##Prequisites
- Have Azure CLI installed. To check this run `az login` on your _Windows Powershell_. If this does not work, find the documentation on how to install Azure CLI in my other wikis.
- Make sure you have installed **python3**, you could check it by running `python` in your _Windows command prompt_. If your version of python does not show on the command line, find the document on correctly installing python in my other wikis.
- Install the latest version of `pip` by running `python -m pip install --upgrade pip` in the _Windows Powershell_ or your _command prompt_. Check if the installation was successful by running `python -m pip --version` in your _command prompt_.
- Have databricks-cli installed. To check whether you already have it installed, run `databricks` in the _Windows Powershell_. If installed, you should receive explanation on the usage of the tool. If nothing happens or an error occurs, find the documentation on how to install databricks-cli in my other wikis
- Have a git client installed. I use git bash. You can download it [here](https://git-scm.com/downloads).

## Steps to update git repository from Azure Databricks
######_Manually filled in variables are indicated with `<>`_


####Within your git client (eg. git bash)
1. If you haven't worked with the repository before, please first clone it to a local directory of your choice.

Clone the repository to your local target folder
```git clone <SSH/HTTPs> ```
  
1.1 If you have cloned the repository to a local directory before, you will first have to navigate to it with `cd <local directory>`. Upon arrival, run ```git pull ``` in order to pull the changes from the git repository to your local directory


####Within Windows powershell

2. log in Azure with 
```az login```


3. Create access to the databricks workspace
```databricks configure --token ```

   3.1   A popup will appear 
``` Databricks Host (should begin with https://):```

   Where you will have to fill in the URL of the databricks resource you want to export directories from (will look like: https://adb-0000000000000000.0.azuredatabricks.net) 

   3.2 And another popup will appear
``` Token: ```

   Here, you will have to fill in the token. If you don't have a token yet, please find the documentation in my other wikis on how to make your own Databricks token. 

4. Export the directory to your local git repository with the -o (overwrite) parameter
   `databricks workspace export_dir -o SOURCE_PATH TARGET_PATH`

   4.1 Avoid spaces in the PATH with <``>, this is next to the '1' button on your keyboard
   
   4.2 Make sure you export the directory to the directory you cloned it in (see step 1).

####Within your git client 
5. Navigate to the git repository and update the full folder
   ``` 
   git add . 
   git commit -m "<informative goes here message>"
   git push
   ```



You might run into some warnings or errors like [LF will be replaced by CRLF](https://stackoverflow.com/questions/5834014/lf-will-be-replaced-by-crlf-in-git-what-is-that-and-is-it-important), but not to worry about these errors.
