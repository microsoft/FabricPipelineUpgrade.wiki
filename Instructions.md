# How to upgrade an ADF Pipeline
## Start with the Tutorial!
If this is your first Upgrade, check out the [Tutorial](https://github.com/microsoft/FabricPipelineUpgrade/wiki/The-FabricPipelineUpgrade-Tutorial).

## Prepare your environment
See [Prepare your environment to Upgrade](https://github.com/microsoft/FabricUpgrade/wiki/Preparing-your-environment-to-Upgrade).

## Collect useful information from your Fabric workspace
You’ll need some details from your workspace. Open a blank text file—you’ll copy the info there.

Open Microsoft Fabric and go to your Data Factory Workspace.

### Note your region
Your workspace is in a **region** like `daily`, `dxt`, `msit`, or `prod`.
Write it down—you’ll need it later.

If you’re not sure, your region is prod. That’s the default, so you can skip adding it if it’s prod.

### Find your workspace ID
See [How To: Find your Fabric Workspace ID](https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Find-your-Fabric-Workspace-ID).
Add the ID to your text file. If you'd like to use workspace name instead of workspace ID, then the cmdlet would require FactoryResourceID and AzureToken to be provided. Details in the section "Using workspace name instead of workspace ID".

## Sign In to Azure and Set Context
Run these commands in PowerShell to sign in and set your subscription and tenant for subsequent Az cmdlets:
```
Add-AzAccount 
Select-AzSubscription -SubscriptionId <your subscription ID>
```

## Get Access Tokens
Run:
```
$adfSecureToken = (Get-AzAccessToken -ResourceUrl "https://management.azure.com/").Token
$fabricSecureToken = (Get-AzAccessToken -ResourceUrl "https://analysis.windows.net/powerbi/api").Token
```

Tokens expire in about an hour. If they do, repeat this step.

## Upgrade your factory resources
### Upgrade All Resources
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -AdfToken $adfSecureToken
```
### Upgrade a single Pipeline
Add -PipelineName:
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName <your Pipeline Name> -AdfToken $adfSecureToken
```
## Complete your Upgrade

```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName  <your Pipeline Name> -AdfToken $adfSecureToken| ConvertTo-FabricResources | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token $fabricSecureToken
```
If your region is prod, you can skip the -Region parameter

## Map your ADF Linked Services to Fabric Connections

```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName  <your Pipeline Name> -AdfToken $adfSecureToken | ConvertTo-FabricResources | Import-FabricResolutions -ResolutionsFilename "<path to your resolutions file>" | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token $fabricSecureToken
```

## Using workspace name instead of workspace ID

```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName  <your Pipeline Name> -AdfToken $adfSecureToken | ConvertTo-FabricResources | Import-FabricResolutions -ResolutionsFilename "<path to your resolutions file>" | Export-FabricResources -Region <region> -Workspace <workspaceName> -FactoryResourceID /subscriptions/<your subscription ID>/resourceGroups/<your Resource Group Name>/providers/MicrosodtDataFactory/factories/<your Factory Name> -Token $fabricSecureToken -AzureToken $adfSecureToken
```

## Enable detailed logging for troubleshooting
Append this parameter to your cmdlet to enable verbose logging

```
-EnableVerboseLogging
```

Refer to the [Tutorial](https://github.com/microsoft/FabricPipelineUpgrade/wiki/The-FabricPipelineUpgrade-Tutorial) for further details.

If the upgrade fails, the PowerShell response will show the reason in the details section.
(For Resolutions failure, see the section below).

## The Resolutions file
See [How To: Add a Connection to the Resolutions File](https://github.com/microsoft/FabricUpgrade/wiki/How-To%3A-Add-a-Connection-to-the-Resolutions-File).
