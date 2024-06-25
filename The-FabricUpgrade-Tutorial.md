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

