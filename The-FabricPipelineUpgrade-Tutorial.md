This is the FabricPipelineUpgrade Tutorial.

In this Tutorial, you will learn:
1) How to prepare for an Upgrade;
2) How to Upgrade an ADF Pipeline to a Fabric Pipeline;
3) What each of the Upgrade steps do;
4) How to interpret and handle any Alerts.

# Prerequisites
To get started, you must complete the following prerequisites:

Tenant: Your ADF and Fabric workspace must be in the same Microsoft Entra ID tenant.
Fabric: A tenant account with an active Fabric subscription - [Create an account for free](https://review.learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial).
Fabric workspace recommendations (Optional): We recommend using a new [Fabric workspace](https://review.learn.microsoft.com/en-us/fabric/fundamentals/workspaces) in the same region as your ADF for upgrades for best performance.
Permissions: [Read access to the ADF workspace and items](https://review.learn.microsoft.com/en-us/azure/data-factory/concepts-roles-permissions#scope-of-the-data-factory-contributor-role) you’ll migrate and [Contributor or higher rights in the Fabric workspace](https://review.learn.microsoft.com/en-us/fabric/security/permission-model#workspace-roles) you’ll write to.
Network and auth: Make sure you can sign in to both Azure and Fabric from your machine (interactive or service principal).

# Prepare to Upgrade
See [Preparing your environment to Upgrade](https://github.com/microsoft/FabricPipelineUpgrade/wiki/Preparing-your-environment-to-Upgrade).

Keep the PowerShell window open; we'll be using it to perform the Upgrade.

# Your first Upgrade
## Create a simple ADF Pipeline
In ADF Studio, create an ADF Pipeline and add a Wait Activity. You can name this Pipeline anything you'd like, but this tutorial will call it `pipeline1`.

**NOTE: If your Fabric Workspace already has a Pipeline named "pipeline1", then you will need to use a different name!**

This is a simple pipeline that will let us examine the steps easily.


## Sign In to Azure and Establish Context
If you haven't already logged in, Run the following commands in your PowerShell window to authenticate your session with Azure and set the subscription and tenant for subsequent Az cmdlets:
```
Add-AzAccount 
Select-AzSubscription -SubscriptionId <your subscription ID>
```
## Retrieve and store ADF Azure Resource Manager Token for the session
``` 
$adfSecureToken = (Get-AzAccessToken -ResourceUrl "https://management.azure.com/").Token
```
## Import a simple ADF Pipeline
The import process can import all ADF resources in a factory if you do not use the -PipelineName  <your Pipeline Name> in the command. To keep it simple let us consider importing a single pipeline within the factory.
In the PowerShell window, type
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName <your Pipeline Name> -AdfToken $adfSecureToken
```
and hit Enter.

This command unzips the pipeline into a JSON object and creates the first "Upgrade Progress."
```
{
  "state": "Succeeded",
  "alerts": [],
  "result": {
    "importedResources": {
      "type": "AdfSupportFile",
      "adfName": "testdatafactory,
      "pipelines": {
        "pipeline1": {
          "name": "pipeline1",
          "properties": {
            "activities": [
              {
                "name": "Wait1",
                "type": "Wait",
                "dependsOn": [],
                "userProperties": [],
                "typeProperties": {
                  "waitTimeInSeconds": 1
                }
              }
            ],
            ],
            "policy": {
              "elapsedTimeMetric": {}
            },
            "annotations": [],
            "lastPublishTime": "2025-09-09T02:46:36Z"
          },
          "etag": "0d029ff9-0000-0100-0000-68bf950c0000"
        }
      },
      "datasets": {},
      "linkedServices": {},
      "triggers": {}
    }
  },
  "resolutions": []
}
```
This command and the following commands will produce this same general "shape." This lets us "chain" the commands together.

The first element of an Upgrade Progress is `state`, which here is `Succeeded`. That's good.

The second element is an array of `alerts`. These Alerts can be errors, warnings, or requests for more information.

The third element is a `result`. The contents of `result` will differ, but it will always contain a top-level item that describes the result of the command you just executed. In this case, the `result` is `importedResources`, which just describes the objects in the ZIP file.

The fourth element is `resolutions`. We'll get to that later...


## Convert your ADF Pipeline to a Fabric Pipeline
Anyway, back to business.

Hit the up-arrow until you get back to the `Import-AdfFactory` command that worked.

Now, append to that string the `ConvertTo-FabricResources` command, so that your command looks like this (don't forget the `|` to chain these commands):
```
Import-AdfFactory -SubscriptionId <your subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Factory Name> -PipelineName  <your Pipeline Name> -AdfToken $adfSecureToken | ConvertTo-FabricResources
```
and hit Enter.

Now, you will see something like this:
```
{
  "state": "Succeeded",
  "alerts": [],
  "result": {
    "exportableFabricResources": [
      {
        "resourceType": "DataPipeline",
        "resourceName": "pipeline1",
        "resolve": [],
        "export": {
          "name": "pipeline1",
          "properties": {
            "activities": [
              {
                "name": "Wait1",
                "type": "Wait",
                "dependsOn": [],
                "userProperties": [],
                "description": null,
                "typeProperties": {
                  "waitTimeInSeconds": 1
                }
              }
            ]
          },
          "annotations": []
        }
      }
    ]
  },
  "resolutions": []
}
```
Note that this still produces the standard Upgrade Progress, but this time, the `result` field contains `exportableFabricResources`. Which makes sense: we are about to export these Fabric Resources!

We'll talk about the `resolve` field later, but, for now, you can see that the `export` field contains a nice Fabric Pipeline with a Wait activity. If you make by hand a Fabric Pipeline with a Wait Activity, this is exactly how its JSON would appear.

Two things to note:
1) If you stop here, you effectively have run a "What-If:" This is what the Upgrade process would make.
2) If you intend to be a Contributor, you can compare this output with the JSON for a manually constructed Fabric Pipeline to see if you're on the right track.

## Collect useful information from your Fabric workspace
Before we can actually export our Fabric Pipeline, we need to collect some useful information about our Fabric Workspace.
There's no easy way to do this, but it's not _too_ horrible.

You're going to need to collect a bunch of random gibberish for use later, so open a blank text document.
You'll be copying some information from your workspace into this document.

Open Microsoft Fabric UX and navigate to your Data Factory Workspace.

### Note your region
Your workspace is in a **region** like `daily`, `dxt`, `msit`, or `prod`.
Do make a note this region; you'll need this information later.

If you don't know what this means, then your region is `prod`. Since `prod` is the default value, you _won't_ need this information later ;).

### Find your workspace ID
See [How To: Find your Fabric Workspace ID](https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Find-your-Fabric-Workspace-ID).

Paste your Fabric Workspace ID into your text document.

**Note that, as long as you are using this Fabric Workspace, its ID won't change, so you don't need to do this again.**

### Acquire your Fabric Access Token
```
$fabricSecureToken = (Get-AzAccessToken -ResourceUrl "https://analysis.windows.net/powerbi/api").Token
```
**Note that your Access Tokens will expire after an hour or so; when it does so, you'll need to acquire access tokens again.

(You will know that your Access Token has expired because the response from `Export-FabricResources` will tell you!)

## Export the Fabric Pipeline
I recommend that you use that text document to hold your PowerShell command. That way, you can just copy and paste whenever you need to.

In your text document, collate all the information into the following form:
```

Import-AdfFactory -SubscriptionId <your Subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Data Factory Name> -PipelineName  "pipeline1" -AdfToken $adfSecureToken | ConvertTo-FabricResources | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token $fabricSecureToken
```

Now, copy your command from the text document into your PowerShell window, and hit Enter.

Wait a few seconds.

You should see the following response in PowerShell:
```
{
    "state": "Succeeded",
    "alerts": [],
    "result": {
      "exportedFabricResources": {
        "pipeline1": {
          "type": "DataPipeline",
          "workspaceId": "<your Workspace ID>",
          "id": "<The GUID of your new Pipeline>,
          "displayName": "pipeline1",
          "description": null
        }
      }
    }
  }
``` 
So, that worked, and the `exportedFabricResources` includes one Pipeline named "pipeline1," and you can see its ID.

Now, take a look at your Fabric Workspace in Fabric UX. You may need to hit refresh to get the latest list of Pipelines. That list of Pipelines (drumroll) now contains "pipeline1." If you open that Pipeline, you will see exactly what you expect.

# Your second Upgrade: Let's copy some data!
This second Upgrade will introduce a few new concepts:
1) Datasets and LinkedServices
2) Resolutions

So, let's get to it.

## Create a Json Blob Copy Pipeline.
The FabricPipelineUpgrader does not (yet!!!) support many different kinds of Datasets, so we'll stick to Azure Blob Storage LinkedServices and JSON Datasets.

In ADF Studio, create a Pipeline that copies a Json file from one folder in your Azure Blob Storage to another folder. The details _shouldn't_ matter.

This tutorial will call this Pipeline `pipeline2` and the Azure Blob Storage `BlobStore1`, but you can name them as you wish.

## Export the ADF Pipeline
The process of exporting the ADF Pipeline remains the same.

This time, though, if you look in the ZIP file, you will see some Datasets and some LinkedServices.


## Convert your ADF Pipeline to a Fabric Pipeline
Just like before, `Import-AdfFactory ... | ConvertTo-FabricResources`.

If you intend to be a Contributor, please read the next section. Otherwise, just jump down to the Export step, below.

Let's take a look at some new things that have appeared in the output. These details won't matter much to a User of this product, but a Contributor should pay a bit of attention here.

First, note that there are _two_ `exportableFabricResources`: one for a Connection, and one for a Pipeline. We've seen a Pipeline in the previous lesson, but there's a bit more in it than there was before.

In the Connection, you should see something like this:
```
{
  "resourceName": "BlobStore1",
  "resourceType": "Connection",
  "resolve": [
    {
      "type": "LinkedServiceToConnectionId",
      "key": "BlobStore1",
      "targetPath": "id",
      "hint": {
        "linkedServiceName": "BlobStore1",
        "connectionType": "AzureBlobStorage",
        "datasource": "...",
        "template": {
          "type": "LinkedServiceToConnectionId",
          "key": "BlobStore1",
          "value": "<Fabric Connection ID>"
        }
      }
    }
  ],
  "export": {
    "id": "00000000-0000-0000-0000-000000000000"
  }
}
```

The `resolve` step basically says, "Find a GUID from somewhere (we'll discuss this in just a minute) and stick it into the `id` field of this exportable Resource." Note that the `id` field in the `export` is just all zeros (the "empty" GUID) for now. This `resolve` step also includes the "hint" that the Export phase will generate if the Exporter cannot complete this step.

If you look at the Pipeline, you will see something similar:
```
"resolve": [
  {
    "type": "AdfResourceNameToFabricResourceId",
    "key": "Connection:BlobStore1",
    "targetPath": "properties.activities[0].typeProperties.source.datasetSettings.externalReferences.connection"
  },
  {
    "type": "AdfResourceNameToFabricResourceId",
    "key": "Connection:BlobStore1",
    "targetPath": "properties.activities[0].typeProperties.sink.datasetSettings.externalReferences.connection"
  }
],
```
These steps say, "Take the Fabric Resource ID from a Connection and stick it into the Copy Activity's source and sink." If you examine the source and sink datasetSettings, you will see an empty GUID exactly at the `targetPath` for these `resolve` steps.

What's going on here? Simply put, the Upgrade step cannot possibly know the Fabric Resource ID of a Connection or Pipeline until _after_ that Connection or Pipeline is created. So, the Upgrader tells the Exporter how to "finish" the exportable Resources.

In order for this to work, the Exporter needs to create its resources in the right order: if A depends on B, then B needs to be created first. Guess what? These resources are in exactly that order!

## Export the Fabric Pipeline (attempt 1)
If you need to refresh your Access Tokens, do so now.

Do the same steps that you performed in the previous lesson.

Oh. That didn't work! This time, the `Import | Convert | Export` command returned:
```
{
    "state": "Failed",
    "alerts": [
      {
        "severity": "RequiresUserAction",
        "details": "Please use the hint and template to create/find a new connection and add its ID to your resolutions.",
        "connectionHint": {
          "linkedServiceName": "BlobStore1",
          "connectionType": "AzureBlobStorage",
          "datasource": "...",
          "template": {
            "type": "LinkedServiceToConnectionId",
            "key": "BlobStore1",
            "value": "<Fabric Connection ID>"
          }
        }
      }
    ],
    "resolutions": [],
    "result": {}
  }
```
(If you read the end of the last step, you may recognize that `connectionHint`).

From the error message, we need to "add [a connection's] ID to your resolutions." Whatever that means. (Don't worry; We'll tell you what it means).

## What went wrong?
The FabricUpgrader does not know how to create Fabric Connections. You, dear user, must help the FabricUpgrader by manually constructing a Fabric Connection and then telling FabricUpgrader when to use this Connection.

First you need a Resolutions file. You can name this whatever you want, but this tutorial will call it "D:\Resolutions.json." Initialize this file by setting its contents to:
```
[
]
```

To add your missing Resolution, see [How To: Add a Connection to the Resolutions File](https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Add-a-Connection-to-the-Resolutions-File) for instructions.

When you've finished, your Resolutions file should contain something like this (your `value` will certainly be different):
```
[
   {
      "type": "LinkedServiceToConnectionId",
      "key": "BlobStore1",
      "value": "fce6a58f-c151-487f-9612-b908039e7eea"
   }
]
```
While you're here, why not add a comment to your Resolution, like this?
```
[
   {
      "comment": "Resolve the ADF 'BlobStore1' LinkedService to the Fabric 'myblob' Connection",
      "type": "LinkedServiceToConnectionId",
      "key": "BlobStore1",
      "value": "fce6a58f-c151-487f-9612-b908039e7eea"
   }
]
```

## The Import-FabricResolutions cmdlet
You can directly import this Resolutions file, just to see what it does.

In your PowerShell window, type:
```
Import-FabricResolutions -rf "D:\Resolutions.json"
```
and hit Enter.

You should see:
```
{
  "state": "Succeeded",
  "alerts": [],
  "result": {},
  "resolutions": [
    {
      "type": "LinkedServiceToConnectionId",
      "key": "BlobStore1",
      "value": "fce6a58f-c151-487f-9612-b908039e7eea"
    }
  ]
}
```
which is, once again, an Upgrade Progress object. This one has the `resolutions` field populated.

You may run the `Import-FabricResolutions` cmdlet any time in the command chain _before_ you run the `Export-FabricResources` cmdlet, and the `resolutions` will be carried along to later stages.

## Export the Fabric Pipeline (this one will work)
If you are keeping your command in a text document, update it by inserting an `Import-FabricResolutions` step between `Convert` and `Export`:
```
Import-AdfFactory -SubscriptionId <your Subscription ID> -ResourceGroupName <your Resource Group Name> -FactoryName <your Data Factory Name> -PipelineName  "pipeline1" -AdfToken $adfSecureToken | ConvertTo-FabricResources | Import-FabricResolutions -ResolutionsFilename "<path to your resolutions file>" | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token $fabricSecureToken

```

If you need to refresh your Access Token, do so now.

As mentioned earlier, you can insert the `Import-FabricResolutions` step anywhere in this chain before the `Export-FabricResources` step; the Resolutions are passed through all later steps (assuming those later steps work).

Run this command in your PowerShell window.

This time, it works!
