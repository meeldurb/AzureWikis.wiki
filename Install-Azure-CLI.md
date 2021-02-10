
# Prerequisites

- Have _Windows Powershell_ installed on your computer

- You can check which version of Powershell you have with `$PSVersionTable.PSVersion`

- Check if Azure CLI is already installed with `az login`. If an error appears proceed this tutorial.

# Installing Azure CLI

- You can install Azure CLI through an .exe intallation file. Download it [here](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli)

- You can also install it through your _Windows Powershell_

# Installing Azure CLI with Powershell

1. Open your Windows Powershell as administrator and run `Invoke-WebRequest -Uri [https://aka.ms/installazurecliwindows](https://aka.ms/installazurecliwindows) -OutFile .\AzureCLI.msi; Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'; rm .\AzureCLI.msi`

This will download and install the latest version of the Azure CLI for Windows. If you already have a version installed, the installer will update the existing version.

2. After the installation is complete, you will need to **reopen PowerShell** to use the Azure CLI.

3. To upgrade to the latest version run `az upgrade`

4. To login to Azure from your Windows Powershell run `az login`

5. You will be redirected to your browser where you need to login with your Azure credentials.
