This is the FabricUpgrade Tutorial.

In this Tutorial, you will learn:
1) how to prepare for an Upgrade;
2) how to Upgrade an ADF Pipeline to a Fabric Pipeline;
3) what each of the Upgrade steps do;
4) how to interpret and handle any Alerts.

# Prerequisites
Before you begin, you will need some workspaces. This document does _not_ cover these processes.

You will need an ADF Workspace, and you will need to "navigate" to that Workspace in ADF Studio.

You will need a Fabric Workspace, and you will need to "navigate" to that Workspace in Fabric UX.

# Prepare to Upgrade
See https://github.com/microsoft/FabricUpgrade/wiki/Preparing-your-environment-to-Upgrade.

Keep the PowerShell window open; we'll be using it to perform the Upgrade.

# Create a simple ADF Pipeline
In ADF Studio, create an ADF Pipeline and add a Wait Activity. You can name this Pipeline anything you'd like, but this tutorial will call it `pipeline1`.

This is a simple pipeline that will let us examine the steps with few complications.

# Export the simple ADF Pipeline
See https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Export-a-Pipeline-from-ADF-Studio

When you're done, you should have a file in your Downloads folder named "pipeline1_support_live.zip".

You can open this ZIP file and see what's inside: there are a few support files, like `diagnostic.json`, and a folder named `pipeline`. Inside the `pipeline` folder is a file named `pipeline1.json` which contains the JSON string for your Pipeline.

Right-click on pipeline1_support_live.zip and select "Copy as path."

# Import the simple ADF Pipeline
In the PowerShell window, type
```
Import-AdfSupportFile -sf <Ctrl-V to paste the path to your support file>
```
and hit Enter.

This command unzips the support file into a JSON object and creates the first "Upgrade Progress."
```
{
  "state": "Succeeded",
  "alerts": [],
  "result": {
    "importedResources": {
      "type": "AdfSupportFile",
      "adfName": "datafactoryqaaogpkbmturm",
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
            "annotations": []
          }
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

# Let's make an Alert!
While we're here, we can see what an Alert looks like.

In your PowerShell window, type:
```
Import-AdfSupportFile -sf "C:\NoSuch.zip"
```
and hit Enter.

Now, you should see:
```
{
  "state": "Failed",
  "alerts": [
    {
      "severity": "Permanent",
      "details": "Failed to load Support File 'C:\\NoSuch.zip'."
    }
  ],
  "result": {},
  "resolutions": []
}
```
whose meaning should be _pretty_ _obvious_.

# Convert your ADF Pipeline to a Fabric Pipeline
Anyway, back to business.

Hit the up-arrow until you get back to the `Import-AdfSupportFile` command that worked.

Now, append to that string the `ConvertTo-FabricResources` command, so that your command looks like this:
```
Import-AdfSupportFile -sf "<downloads>\pipeline1_support_live.zip" | ConvertTo-FabricResources
```
(I don't know where your support file is, so I can't tell you _exactly_ what that path looks like).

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

We'll poke at the `resolve` field later, but, for now, you can see that the `export` field contains a nice Fabric Pipeline with a Wait activity. If you make by hand a Fabric Pipeline with a Wait Activity, this is exactly how its JSON would appear.

# Export the Fabric Pipeline
