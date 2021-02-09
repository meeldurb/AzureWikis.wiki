## Creating Azure Machine learning Linked Service in ADF 

### In Azure Data Factory
Subscription Id:
- You get this information out of the resource:
`73571ba3-7bb2-4e92-b225-6a67ac299b67`

Resource group name
- Resource group you want to connect to

Azure Machine Learning workspace name
- AML workspace you want to connect to

Tenant
- A dedicated and trusted instance of Azure AD
- You can find by hovering over your user avatar
`9bc096ab-f225-476e-8e92-260401469868`

Service principal ID
- Is an identity that allows applications, automated processes and tools to access Azure resources. The role assigned to the service principal will define the level of access to the resources. It is possible to define the role at the subscription, resource group or resource level.
- No managed Identity (see sources)
- To acquire service principal ID, follow the steps mentioned below
- At the end of the process, you will obtain alot of IDs, the correct one is the ApplicationID
- ApplicationId         : 
`329bb32d-9372-402d-ae8c-6d23f094ee75`

AKV linked Service
- Create an Azure Key Vault Linked Service
- hand it a name, in what subscription, and the KV name
`Subscription: 
`Azure Key vault name: 

Secret name
- The secret you've created in the steps below


Secret version
- It will automatically take the latest version

Give access permission to the resources in the Azure KV
- AML resource
- Data factory
- User toegang
- Don't forget to hit the SAVE button!!


### Create keys & obtain Service Principal ID
#### AD Service Principal credential to keyvault (powershell) 
 
_The next powershell/Cloudshell commands contain the steps for creating the application (service principal) Credentials and placing these in the Keyvault.
For creation of the service principal extra permissions are requested. 
Manually filled in variables are indicated with `<>`.
In this case we create the service principal called: adlsgen2databricksapp._ 
 
1. Connect to AzureAD!!
	`Connect-AzureAD`
2. Create the variables for generating the app/service principal key. 
2.1 Create a variable with the service principal information.
`$Sp = Get-AzureRmADServicePrincipal -displayName '<service principal Name>'` 
_Service principal name =  adlsgen2databricksapp_

3. Permission to thee service principal / app
3.1 Request the owners of the app
`Get-AzureADServicePrincipalOwner -objectId $Sp.Id` 
3.2 If you're not one of the owners, then you have to request the owners to make you a co-owner. If the Owner can't reach the app through the Azure Portal, they can add an extra owner through the cloudshell with the following command: 
`Add-AzureADServicePrincipalOwner -ObjectId $sp.Id -RefObjectId $user.ObjectId`
	
4. Create the service principal credentials (login for DaBi) 
_Note:  key credential and credential are different,  the command  `New-AzureADServicePrincipalKeyCredential`  does not create the correct output. The output of these commands can only be (re)placed in a variable._
`$newCredential = New-AzADSpCredential -ObjectId $sp.Id`

5. Place the credential in akeyvault within the subscription 
Enter your keyvault name and your chosen secret name, in order to create your new secret. 
`Set-AzureKeyVaultSecret -VaultName '<YourKeyVaultName>' -name '<TheKeyName>' -SecretValue $newCredential.Secret`
5.1 If this does not work, check whehter there actually is a keyvault in the subscription with
	`Get-AzureRmKeyVault`

6. Obtain the service principal names etc
`$ sp`
You will get similar output:
	
```
ServicePrincipalNames : {https://[spname].com/etcetcetc}
	ApplicationId         : <long string value>
	ObjectType            : ServicePrincipal
	DisplayName           : [name]
	Id                    : <long string value>
	Type                  :
```
6.1 The service principal ID that you will need is the applicationID

