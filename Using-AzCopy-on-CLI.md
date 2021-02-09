# Prerequisites

- Have _Windows Powershell_ installed on your computer

- You can check which version of Powershell you have with `$PSVersionTable.PSVersion`

- Check if Azure CLI is already installed with `az login`. If an error appears, make sure you first follow the [__Install Azure CLI__ wiki](https://github.com/meeldurb/AzureWikis/wiki/Install-Azure-CLI) .

- Download the `azcopy` executable [here](https://docs.microsoft.com/nl-nl/azure/storage/common/storage-use-azcopy-v10), save it, and _unzip_ it in a folder of your choice. 

# Using AzCopy on CLI

1. Open _Windows Powershell_ from the Windows start menu
2. Navigate to where you unzipped the AzCopy folder with `cd` untill you reach the folder that contains `.exe` file  For example
```
'C:\Users\[yourusername]\your\local\directory\[...]'
```
> **Note:** Command line is sensitive for punctuation marks. So make sure you use the **quotation marks!** to seal off your 'string'.
3.  To check if you are in the correct folder to run AzCopy, type `.\azcopy.exe` and hit enter. Here, you will receive information on tool usage
4. Use `.\azcopy.exe [command] --help` for more info about a command

## Cloning container to different location (in same Storage Account)
This is for cloning/copying a blob in the same storage account, but different containers. Convenient when you might want back-up or duplicate your data.
1. First you have to retrieve the SAS-token of the storage account. Follow the instructions on [this page](https://adamtheautomator.com/azure-sas-token/#:~:text=The%20most%20straightforward%20way%20to,then%20click%20Shared%20access%20signature.) to help you out.
2. Copy the SAS token from Azure
3. Define the SAS token in a variable on _Windows Powershell_ with `$token=` so you can use it for (easier) later reference. For example:
```
$token= ?sv=2021-02-09[...]
```
4. Retrieve the URL of the container 
	4.1 Navigate to the container in the Azure portal
	4.2 In the menu click on **Properties**
	4.3 Copy the URL of the container
5. To copy/clone the container you now have to run
```
.\AzCopy.exe copy ('[https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]])
('[https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]]) --recursive
```
For example: 
``` 
.\AzCopy.exe copy ('[https://[RG].blob.core.windows.net/[containername]'+$token) (https://[RG].blob.core.windows.net/[containername]'+$token)  --recursive

```
6. If this was succesfull you should see some `INFO` notifications appearing on your screen
7.  Also a log file is created in your local user directory



## Uploading local directory to container (in Azure Storage Account)
This is for uploading a local directory to a container in an Azure storage account. Convenient when you might want to transfer local data to the cloud.
1. First you have to retrieve the SAS-token of the storage account. Follow the instructions on [this page](https://adamtheautomator.com/azure-sas-token/#:~:text=The%20most%20straightforward%20way%20to,then%20click%20Shared%20access%20signature.) to help you out.
2. Copy the SAS token from Azure
3. Define the SAS token in a variable on _Windows Powershell_ with `$token=` so you can use it for (easier) later reference. For example:
```
$token= ?sv=2021-02-09[...]
```
3. If you have not yet created a container for this storage account, do so now.
4. Retrieve the URL of the container 
	4.1 Navigate to the container in the Azure portal
	4.2 In the menu click on **Properties**
	4.3 Copy the URL of the container
5. To  upload your local directory to the container you now have to run
```
.\AzCopy.exe copy 'path/to/your/local/dir'
'[https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]] --recursive=true
```
For example: 
``` 
.\AzCopy.exe copy 'C:\Users\[username]\data\[etc...]' ('[https://[RG].blob.core.windows.net/[containername]/[path/to/directory]'+$token)--recursive=true

```
6. If this was successful you should see some `INFO` notifications appearing on your screen
7. Additionally a log file is created in your local user directory
8. To check whether your upload was successfull, you could navigate to your Azure Container and blobs.