This document is intended to provide a high-level design overview for Contributors.

The real design document is, of course, the code itself; this document should help you get started.

Some parts of this document will make a _lot_ more sense after you have completed the [Tutorial](https://github.com/microsoft/FabricPipelineUpgrade/wiki/The-FabricUpgrade-Tutorial), so please do that!

# A quick note
You might think to use the `[JsonTransformation]` attribute on some model classes. Unfortunately, this requires loading a NuGet package that is not immediately available to PowerShell. If you know how to fix this issue, consider contributing such a fix.

# Building and trying the module
After you have cloned the Repository (see [How To: Become a Contributor](https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Become-a-Contributor) for instructions), then you can build the VS2002 solution in `<repository root>\FabricUpgradePowerShellModule\FabricUpgradePowerShellModule\FabricUpgradePowerShellModule.sln`.

Once you've built the module, you should see FabricPipelineUpgrade.dll in the ToPublish/Microsoft.FabricPipelineUpgrader folder. If you want to import this module from your local build, you can directly import the DLL that you built. Right-click on the DLL and select "Copy as path". Then, in a PowerShell 7 (x64) window, type:
```
Import-Module <Ctrl+V to paste that path to FabricPipelineUpgrade.dll>
```
and hit Enter.

To verify that all went well, in that PowerShell window, type:
```
Get-Module FabricPipelineUpgrade
```
and hit Enter. You should see:
```
ModuleType Version    PreRelease Name                                ExportedCommands
---------- -------    ---------- ----                                ----------------
Binary     1.0.0.0               FabricPipelineUpgrade                       {Import-AdfSupportFile, ConvertTo-FabricResources…
```
To further inspect the module, type
```
Get-Command -Module FabricPipelineUpgrade
```
and hit Enter. You should see:
```
CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Cmdlet          ConvertTo-FabricResources                          1.0.0.0    FabricPipelineUpgrade
Cmdlet          Export-FabricResources                             1.0.0.0    FabricPipelineUpgrade
Cmdlet          Import-AdfSupportFile                              1.0.0.0    FabricPipelineUpgrade
Cmdlet          Import-FabricResolutions                           1.0.0.0    FabricPipelineUpgrade
```

# The General Structure

## The FabricUpgradeProgress
The FabricUpgradeProgress is a class that is both the input and the output from each stage of Upgrading.

By making the input and output the same class, we can easily chain together a sequence of FabricUpgrader cmdlets by using the PowerShell "pipe" feature:
```
Import-AdfSupportFile ... | ConvertTo-FabricResources | Export-FabricResources ...
```
Each of these cmdlets examines the FabricUpgradeProgress produced by the previous cmdlet.
1) Each cmdlet will include in its output all "alerts" appearing in the "running" progress.
2) If the "running" progress includes errors, then the cmdlet will skip its own operations and return that same progress.
3) If the "running" progress includes `resolutions`, then the cmdlet will include those `resolutions` in its output.

> A note to Contributors: It has occurred to me to make the FabricUpgradeProgress strictly cumulative; in other words, each cmdlet only _adds_ information to the progress. This would cause the final progress to include the product of Import, Convert, and Export. I still like this idea, but the final progress was less legible to a human.

## The ExposedCommands
The `ExposedCommands.cs` file includes the PowerShell cmdlets that are exposed by the FabricUpgrade PowerShell Module.

The `ToPublish/Microsoft.FabricPipelineUpgrade/Microsoft.FabricPipelineUpgrade.psd1` file has the same list of exposed commands.

These cmdlets are absolutely standard cmdlets; there's nothing special here.

The [Tutorial](https://github.com/microsoft/FabricPipelineUpgrade/wiki/The-FabricUpgrade-Tutorial) and [Instructions](https://github.com/microsoft/FabricPipelineUpgrade/wiki/Instructions) show how these cmdlets work.

## The FabricUpgradeHandler
Each cmdlet calls into a FabricUpgradeHandler method with its parameters. The code places the vast bulk of the work in the FabricUpgradeHandler in order to make the FabricUpgrader testable.

## The Import stage
During Import-AdfSupportFile, the FabricUpgrader builds an AdfSupportFileImporter, which unzips the support file and produces a FabricUpgradeProgress whose `result` includes an `importedResources` property for use in the Convert stage.

## The Convert (aka Upgrade) stage
ConvertTo-FabricResources accepts a FabricUpgradeProgress whose `result` includes an `importedResources` property.

This stage produces a FabricUpgradeProgress whose `result` includes an `exportableFabricResources` property. 

This stage is the stage most in need of contribution: All of the work to convert Activities and Datasets from ADF to Fabric occurs here.

## The Export stage
The Export-FabricResources stage accepts a FabricUpgradeProgress whose `result` includes an `exportableFabricResources` property.

This stage invokes the Fabric PublicAPI endpoints to create or update Fabric Items (aka Resources aka Artifacts).

This stage produces a FabricUpgradeProgress whose `result` includes an `exportedFabricResources` property.

Currently, there is no expectation that the output from this stage will be fed into any other stage: this is the end of the line.

# Exporting Fabric Resources
We'll start at the end, so we can motivate the earlier stages.

The Export-FabricResources stage calls the Fabric PublicAPI endpoints to create or update the Fabric Resources.

The input FabricUpgradeProgress contains a list of `exportableFabricResources`, and each entry in this list is a FabricExportInstruction. The `export` property of a FabricExportInstruction describes the Fabric Resource to create.

For a Pipeline (the PublicAPI calls it a "DataPipeline"), the `export` property should be identical to the JSON you would see in the Fabric UX.

For a Connection, well, the `export` property is a bit odd. We'll talk about "exporting" Connections later. 

## Simple Exports
Some Exports are simple: there's one Pipeline with no dependencies.

When this happens, the Export stage is not very interesting: Export just creates the necessary PublicAPI payloads and calls the necessary PublicAPI endpoints.

## Exports with dependencies
Other Exports are more complicated: A Pipeline may "depend on" other Fabric Resources:
1) A Copy Activity requires Connections.
2) An ExecutePipeline or InvokePipeline requires the invoked Pipeline to exist.

There are two ways to view a dependency:
1) Fabric will not allow you to create a Pipeline with a Copy Activity whose Connection ID is not valid.
2) When we make a Pipeline, we need to populate the IDs of that Pipeline's dependencies in the Pipeline's payload before we create the Pipeline.

### Sorting the Export of Resources
Consider an Export of two Resources, A and B, where A "depends on" B. For example, Pipeline A has an ExecutePipeline Activity that executes Pipeline B.
Once we have created B, then we need to populate a property in Pipeline A's payload with Pipeline B's ID.

We cannot possibly know the ID of Pipeline B until _after_ we have created B, so we need to wait until the Export phase to "finish" Pipeline A's payload.

In order for this to work, we need to create Fabric Resources in a specific order: If A depends on B, then we must create B first. Then we can "finish" A's payload with B's Fabric Resource ID, and then we can create A.

Fortunately, all _functional_ ADF and Fabric Pipelines form a [Directed Acyclic Graph (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph), where each vertex is a Resource, and each dependency is a directed edge. Because this is true, we can "sort" this DAG using a [topological sort](https://en.wikipedia.org/wiki/Topological_sorting) of these Resources to compute the correct order in which to create Resources. The `PreSort` and `Sort` methods in the **Convert** stage exist precisely to perform these essential tasks.

(It's _possible_ to "describe" two Pipelines that call ExecutePipeline on each other, but we will not consider that to be _functional_).

### Finishing a Resource before Export
Now we have arranged the Export instructions to create the Fabric Resources in the correct order.

Before we can create a Fabric Resource, we may need to populate its payload with the IDs of previously created Resources. We do this by executing the ResolveSteps in the `resolve` property of the progress. (See the [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial) for examples of the `resolve` property).

For the moment, we will ignore the ResolveStep of an exported Connection. It deserves its own discussion. For now, we will assume that the Connection has been "exported" and has a Fabric Resource ID, and now it's time to Export a Pipeline that includes a Copy Activity that needs that Connection ID.

But first! When the FabricExportMachine "exported" the Connection, it added a Resolution for that Connection. This list was initialized with the Resolutions in the FabricUpgradeProgress (again, see the [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial) to explain that sentence). The new Resolution for the Connection looks like this:
```
{
  "type": "AdfResourceNameToFabricResourceId",
  "key": "Connection:BlobStore1",
  "value": "56655558-4e18-4278-ab79-3a72ab33940b"
}
```
where the `value` is the Connection ID. A similar Resolution would be added when we create a Pipeline.

A ResolveStep for the Pipeline with a Copy Activity will look like this:
```
{
  "type": "AdfResourceNameToFabricResourceId",
  "key": "Connection:BlobStore1",
  "targetPath": "properties.activities[0].typeProperties.source.datasetSettings.externalReferences.connection"
}
```

When the PipelineExporter sees this ResolveStep, it asks the FabricExportMachine to "resolve" the `type` and `key` to a GUID and the FabricExportMachine returns the `value` from the Resolution (i.e., the Connection ID). Then, the PipelineExporter sticks that GUID at the `targetPath` of the Pipeline's JSON payload. That `targetPath` is exactly where this Connection ID needs to go.

## Exporting a Connection
Since we're talking about Export, we may as well be complete and discuss this now.

You may have noticed earlier that we don't export a Connection, we "export" a Connection. Those air-quotes are there because the FabricUpgrader does not actually create a Connection. Instead, the user manually creates a Connection, and tells the FabricUpgrader the Connection's ID. The FabricUpgrader uses this to _pretend_ to create a Connection.

In the [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial), you saw how the user did this: the user sent a list of Resolutions to the FabricUpgrader, each of which said, "For this LinkedService, pretend to create a Connection and pretend you got back this GUID."

The ConnectionExporter sees a ResolveStep in its instructions:
```
{
   "type": "LinkedServiceToConnectionId",
   "key": "BlobStore1",
   "targetPath": "id",
   ...
}
```
The ConnectionExporter asks the FabricExportMachine to resolve this `type` and `key`. The FabricExportMachine finds this `type` and `key` in the Resolutions **provided by the user** and returns that Resolution's `value`.

The ConnectionExporter uses that value to populate its `export` payload, which initially looks like this:
```
{
   "id": "00000000-0000-0000-0000-000000000000"
}
```
The ConectionExporter does NOT actually create a Connection; it just returns this ID to the FabricExportMachine. The ConnectionExporter _pretends_ to create a Connection and _pretends_ to get back this ID.

The FabricExportMachine has no idea that it has been deceived, so it adds this ID to _its_ list of Resolutions:
```
{
  "type": "AdfResourceNameToFabricResourceId",
  "key": "Connection:BlobStore1",
  "value": "56655558-4e18-4278-ab79-3a72ab33940b"
}
```
exactly "as though" the ConnectionExporter had actually created the Connection. (Note that the `type` is `AdfResourceNameToFabricResourceId`, which is the `type` of Resolution that the FabricExportMachine makes after an Exporter creates a Fabric Resource).

Above, we saw how the PipelineExporter uses this new Resolution to populate a field in a Copy Activity.

This is a consistent system, and it's good to be consistent. This system also isolates the details of "exporting" a Connection; this way, if we ever _do_ really export a Connection, we need to change only the ConnectionExporter.

> This is a ripe fruit for a Contributor: if the ConnectionExporter could actually create a Connection, that would be wonderful. We would still need the user to provide a Resolution that described _credentials_ for this new Connection, but that would be much easier than forcing the user to manually create a Connection. Further, I have seen rumors that there is now some PublicAPI endpoint to create a Connection, so maybe this isn't too far-fetched an idea.

# The Convert stage
The Convert stage needs to make the `exportableFabricResources` that the Export stage needs. Now that we understand what the Export stage needs, let's see how the Convert stage actually makes that.

The Convert stage is built around a set of classes called Upgraders. Each type of Upgrader converts an ADF Pipeline, Activity, Dataset, or LinkedService into a corresponding Fabric Pipeline, Activity, DatasetSettings, or Connection.

The FabricUpgradeMachine performs these conversions by executing each of the following steps. 

Note: Each step invokes a method on _all_ Upgraders before moving on to the next step; this prevents us from accidentally creating a Fabric Resource and then failing to make a later Fabric Resource.

Note: If any Upgrader generates an Alert other than a Warning, then the FabricUpgradeMachine will finish the current step (to collect _all_ the Alerts for this step) but will not continue on to the subsequent steps.

## Build Upgraders
The UpgradeMachine constructs an Upgrader object for each of the ADF Resources described in its input progress.

## Compile Upgraders
The FabricUpgradeMachine "Compiles" each Upgrader. This step combines a "pre-check" and useful preparations.

Here, each Upgrader validates its ADF Resource's properties. It may also do a little preparation for later steps. For example, a PipelineUpgrader will build the Upgraders for each of its Activities. An IfConditionActivityUpgrader will build the Upgraders for each if its "subActivities."

If the ADF Resources imported from an ADF Support File contain a Dataset that we cannot upgrade, then in the Compile step, the UnsupportedDatasetUpgrader will generate an Alert that prevents the FabricUpgradeMachine from continuing to later steps. These same Alerts will "short-circuit" the Export stage. Ditto for unsupported LinkedService types.

If we try to upgrade a Trigger, then the UnsupportedTriggerUpgrader will simply generate a Warning to tell the user that it did not Upgrade the Trigger.

If we try to upgrade an unsupported Activity, then the UnsupportedActivityUpgrader will
1) Make a "stub" Activity (Wait for 0 seconds), and
2) Generate a Warning to tell the user about this.
We handle unsupported Activities this way in order to show the user what we _can_ do, and how close we are to doing what they want.

## PreSort and Sort Upgraders
When discussing the Export stage, above, we saw what this step does: it sorts the Upgraders into an order that can be Exported.

## Generate Export Instructions
Now we get to the meat of the FabricUpgrader. This step extracts from each Upgrader the "ExportInstructions" that will be passed on to the Export-FabricResources cmdlet.

Each ExportInstruction contains a `resolve` property that tells the Exporter how to "finish" the payload for the Fabric Resource.

Each ExportInstruction contains an `export` property that contains the payload that is sent to the PublicApiClient to create a Fabric Resource.

### EvaluateSymbol()
The core of each Upgrader is the `EvaluateSymbol()` method. Here, each Upgrader produces an object that describes (part of) itself to another Upgrader or to the FabricUpgradeMachine.

The implementation of `EvaluateSymbol()` is pretty generic: It accepts the "name" of the Symbol to produce and returns a generic object to the caller.

The PipelineUpgrader produces an ExportInstruction that is passed along to the Export stage. To do so, it collates the ExportInstructions from each of its Activities.

An ActivityUpgrader produces a Fabric Activity object that is incorporated into a Pipeline's ExportInstruction. An ActivityUpgrader may also produce part of the `resolve` property of its Pipeline's ExportInstruction.

A DatasetUpgrader produces a `datasetSettings` that appears in an Activity. A DatasetUpgrader also produces part of the `resolve` property of its Activity's Pipeline's ExportInstruction.

A LinkedServiceUpgrader produces an ExportInstruction that is special. We've seen this special ExportInstruction earlier, when discussing the Export stage. This ExportInstruction is mostly just a `resolve` property, and that `resolve` property contains a "hint" to help the user create a new Connection and add its Resolution.

TODO: A TriggerUpgrader

### The PropertyCopier
A major part of converting an ADF Resource into a Fabric Resource is copying properties from the ADF Resource JSON into the Fabric Resource JSON. To facilitate this, the FabricUpgrader includes a class called PropertyCopier. A PropertyCopier is initialized with a "source" JSON and a "target" JSON. Its job is to copy properties from the source to the target in its `Copy()` method.

There is a bit more to it:
1) The PropertyCopier "validates" each property that it copies, to ensure that the value does not contain any references to illegal properties, like GlobalConfiguration.
2) The PropertyCopier also deals with Dataset and LinkedService Parameters, discussed below.

The PropertyCopier has a few different methods and parameters, so be sure to at least glance at this class.

It also has a `Set()` method, to assign a constant value to a property.
 
### Handling Parameters
A Dataset and a LinkedService expose a set of Parameters. These Parameters can be included in a property of the Dataset or LinkedService (via an Expression aka "Dynamic Value").

Definition: A Parameter Assignment is the assignment of a value to a Parameter, like "folderPath = Primary". It is a mapping of a Parameter to an actual value. (It gets tricky when a Parameter Assignment is "folderPath = @pipeline().parameters.FolderPath," but we handle that).

When Upgrader A wants Upgrader B to evaluate a Symbol, the Upgrader A may pass a set of Parameter Assignments to the call to `EvaluateSymbol()`. Upgrader B then uses those values to modify the properties returned in the Symbol.

An example is probably easiest here.

A Json Blob Dataset exposes a Parameter named "folder" with a default value of "ABC", and its "folderPath" property is the Expression `@dataset().folder`.

A CopyActivityUpgrader uses this Dataset for its source and sink but uses different Parameter Assignments for the two uses: For the source, "folder" is "Primary" and for the sink, "folder" is "Backup". This Copy Activity is copying some file from the Primary folder to the Backup folder.

The CopyActivityUpgrader needs to fill in the `datasetSettings` for its source, so it asks the DatasetUpgrader to evaluate the Symbol `datasetSettings` with "folder = Primary".

The DatasetUpgrader (temporarily and locally) applies this Parameter Assignment (frolic through the code for the details) and returns a Symbol whose "folderPath" property is "Primary".

Then, the CopyActivityUpgrader repeats this process for its sink. This time, the DatasetUpgrader returns a Symbol whose "folderPath" is "Backup".

If the Copy Activity had not specified a Parameter Assignment for "folder," then the DatasetUpgrader would use the default value of "ABC".

## Package up the Output
All that's left is to build the FabricUpgradeProgress object that is passed to the Export stage.

The `result` field of this progress contains an `exportableFabricResources` property, which contains all the ExportInstructions built by the Convert stage.

# The Tests
The tests for this module are found it the FabricUpgradePowerShellModuleTests project.

This project contains some subfolder that hold the test configuration files, the ADF support files, and a few Resolutions files.

There are three main classes of tests, described in the sections to follow.

## Tests overview
Most of the tests use a test configuration file. Each test configuration contains the inputs and expected outputs for a variety of tests. These test configurations specify an ADF support file to load, an initial FabricUpgradeProgress, some additional operations (like resolutions, etc.), and some expected outputs.

## Expression tests
There are a handful of tests for expression evaluation, expression validation, and some Parameter Assignments.

## Handler tests
These tests verify the behavior of the system for Import-AdfSupportFile, Import-FabricResolutions, and ConvertTo-FabricResources.

Basically, everything except the last bit in Export-FabricResources (which is covered in the End-to-End tests).

## End-to-End tests
Okay, not _quite_ end-to-end. We don't actually invoke the cmdlet entrypoints. These tests verify all of the steps for the Import | Convert | Export pipeline.

There are a few details worth discussing.

### The HttpClientFactory
The FabricUpgrade module lets us (sort of) inject an HttpClientFactory into the PublicApiClient. If you look in the `Services` class, you will see this global factory that makes HttpClients. We perform this half-injection so we can override the HttpClient's behavior with a DelegatingHandler that calls into our TestPublicApiEndpoints class rather than make a real HTTP call. This means that even the PublicApiClient code is fully tested!

### The TestPublicApiEndpoints
The TestHttpClientFactory makes HttpClients that are initialized with a DelegatingHandler that "diverts" the Http Request pathway. This DelegatingHandler sends the Http Request to the TestPublicApiEndpoints and returns the response from that call.

The TestPublicApiEndpoints object acts a lot like the "real" PublicAPI REST endpoints. You can dig around in this class for a while to see all the cool stuff that it does.

This class lets us simulate a few behaviors:
1) We can "prestock" some Pipelines: If a Pipeline already exists, then the PublicApiClient should **update** that Pipeline.
2) We can "reserve" a Pipeline name: If the PublicApiClient tries to create a Pipeline with a "reserved" name, then the PublicAPI returns a specific error message. The TestPublicApiEndpoints class returns the same error.
3) We can check which calls the PublicApiClient made.
4) We can inspect the objects that were created or updated with `ReadItemDirectly()`. This lets us verify that the Upgrader sent the correct payloads.

### Pre-generated GUIDs
We don't want the TestPublicApiEndpoints to return hardcoded GUIDs; a copy-paste error could result in bad code passing when it should not.

Therefore, the E2E test "pre-generates" a list of GUIDs and sends that to the TestPublicApiEndpoints.

That could make testing difficult: What should a test expect for a Pipeline ID if these are generated at runtime?

To handle this, the E2E test loads its test configuration, and then "tweaks" a few selected locations in the expected values to match the pre-generated GUIDs. This happens in `EndToEndTestConfiguration.UpdateItemGuids()`.

### GuidSubstitutions
In a few of the test configuration files, you will see a `guidSubstitutions` properties. This is used to ensure that an "expectedItem" that has an ExecutePipeline activity will get the GUID of the other Pipeline in the right spot.

This operation modifies the `expectedItems` to match the pre-generated GUID that will be assigned to the invoked Pipeline.

This operation also happens in `EndToEndTestConfiguration.UpdateItemGuids()`.

### JsonUtils.DeepCompare()
This method replicates JToken.DeepEquals() and also identifies the location and nature of all of the mismatches. This is a lot more powerful than DeepEquals().
