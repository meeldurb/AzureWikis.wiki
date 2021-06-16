## Creating Azure Machine learning Linked Service in ADF 

### In Azure Data Factory

#### *Subscription Id*
- You get this information out of the resource:
`<long string>`

#### *Resource group name*
- Resource group you want to connect to
`<RG name>`

#### *Azure Machine Learning workspace name*
- AML workspace you want to connect to
`<AML Workspace name>`

#### *Tenant*
- A dedicated and trusted instance of Azure AD
- You can find by hovering over your user avatar
`<long string>`

#### *Service principal ID*
- Is an identity that allows applications, automated processes and tools to access Azure resources. The role assigned to the service principal will define the level of access to the resources. It is possible to define the role at the subscription, resource group or resource level.
- No managed Identity (see sources)
- To acquire service principal ID, [Follow the steps in this wiki](https://github.com/meeldurb/AzureWikis/wiki/Create-keys-&-obtain-Service-Principal-ID)
- At the end of the process, you will obtain alot of IDs, the correct one is the ApplicationID
- ApplicationId         : 

`<long string>`

#### *AKV linked Service*
- Create an Azure Key Vault Linked Service
- hand it a name, in what subscription, and the KV name

`Subscription: <subscription name>` 
`Azure Key vault name: <key vault name>`

#### *Secret name*
- The secret you've created. [Find the steps in this wiki](https://github.com/meeldurb/AzureWikis/wiki/Create-keys-&-obtain-Service-Principal-ID).

`<secret name>`

#### *Secret version*
- It will automatically take the latest version

#### *Give access permission to the resources in the Azure KV*
- AML resource
- Data factory
- User access
- Don't forget to hit the SAVE button!!