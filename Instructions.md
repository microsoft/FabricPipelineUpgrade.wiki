# How to upgrade an ADF Pipeline
## Check out the Tutorial!
If this is your first Upgrade, do consider enjoying the [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial).

## Prepare your environment
See [Prepare your environment to Upgrade](https://github.com/microsoft/FabricUpgrade/wiki/Preparing-your-environment-to-Upgrade).

## Collect useful information from your Fabric workspace
You're going to need to collect a bunch of random gibberish for use later, so open a blank text document.
You'll be copying some information from your workspace into this document.

Open Microsoft Fabric UX and navigate to your Data Factory Workspace.

### Note your region
Your workspace is in a **region** like `daily`, `dxt`, `msit`, or `prod`.
Do make a note this region; you'll need this information later.

If you don't know what this means, then your region is `prod`. Since `prod` is the default value, you _won't_ need this information later ;).

### Find your workspace ID
See [How To: Find your Fabric Workspace ID](https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Find-your-Fabric-Workspace-ID).

Paste your Fabric Workspace ID into your blank text document.

## Sign In to Azure and Establish Context
If you haven't already logged in, Run the following commands in your PowerShell window to authenticate your session with Azure and set the subscription and tenant for subsequent Az cmdlets:
```
Add-AzAccount 
Select-AzSubscription -SubscriptionId <your subscription ID>
```

## Retrieve Azure Resource Manager Token (used by ADF) and Fabric Access Token
```
$adfSecureToken = (Get-AzAccessToken -ResourceUrl "https://management.azure.com/").Token
$fabricSecureToken = (Get-AzAccessToken -ResourceUrl "https://analysis.windows.net/powerbi/api").Token
```

Note that the Access Tokens will expire after an hour or so; when they do, you'll need to repeat these steps.

## It's time to Upgrade
If you want to upgrade all the resources within your ADF all at once, Run this command
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -AdfToken $adfSecureToken
```
If you want to selectively upgrade a pipeline within a data factory, you need to chain the command with -PipelineName as shown below:
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName <your Pipeline Name> -AdfToken $adfSecureToken
```
Now, you're ready to Upgrade!

1) In your PowerShell window, type
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName  <your Pipeline Name> -AdfToken $adfSecureToken| ConvertTo-FabricResources | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token $fabricSecureToken
```
2) If you need to include "Resolutions," (covered in the [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial) and discussed below), then you can type
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName  <your Pipeline Name> -AdfToken $adfSecureToken | ConvertTo-FabricResources | Import-FabricResolutions -ResolutionsFilename "<path to your resolutions file>" | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token $fabricSecureToken
```
3) If your Region is `prod`, then you can omit that parameter; `prod` is the default value.
4) Ta da!

The Fabric Upgrade fails, then the object returned from the PowerShell command will show you the reason.
The "details" in the response should be helpful.
(If this is a Resolutions failure, then, see below).

## The Resolutions file
See [How To: Add a Connection to the Resolutions File](https://github.com/microsoft/FabricUpgrade/wiki/How-To%3A-Add-a-Connection-to-the-Resolutions-File).
