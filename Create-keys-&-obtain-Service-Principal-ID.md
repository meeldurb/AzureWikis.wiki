### Create keys & obtain Service Principal ID
#### AD Service Principal credential to keyvault (powershell) 
 
_The next powershell/Cloudshell commands contain the steps for creating the application (service principal) Credentials and placing these in the Keyvault.
For creation of the service principal extra permissions are requested. 
Manually filled in variables are indicated with `<>`.
In this case we create the service principal called: adlsgen2spapp._ 
 
1. Connect to AzureAD!!
	`Connect-AzureAD`
2. Create the variables for generating the app/service principal key. 
2.1 Create a variable with the service principal information.
`$Sp = Get-AzureRmADServicePrincipal -displayName '<service principal Name>'` 
_Service principal name =  adlsgen2spapp_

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
5.1 If this does not work, check whehter there actually is a keyvault in the subscriptioon with
	`Get-AzureRmKeyVault`

6. Obtain the service principal names etc
`$ sp`
You will get similar output:
	
```
ServicePrincipalNames : {https://<companyname>.com/etcetcetc}
	ApplicationId         : <long string value>
	ObjectType            : ServicePrincipal
	DisplayName           : adlsgen2spapp
	Id                    : <long string value>
	Type                  :
```
6.1 The service principal ID that you will need is the applicationID