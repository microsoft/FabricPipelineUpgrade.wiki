So, you want to add an Upgrader!

It's dangerous to go alone! Take this.

# Some general guidelines

## Go through the Tutorial and the Design overview
You can find the tutorial here: [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial).

You can find the Design overview here: [Design overview for Contributors](https://github.com/microsoft/FabricUpgrade/wiki/Design-overview-for-Contributors).

## Pick an Upgrader
See the list of "Highest priority to add" lists [here](https://github.com/microsoft/FabricUpgrade/wiki/Supported-Functionality) to select a valuable candidate.

## Familiarize yourself with the Resource you want to Upgrade
Some Resources are quite simple. The Wait Activity and the Fail Activity, for example, require little research. Alas, those are probably already handled. 

Other Resources get pretty complicated: There are options that create different variations, or there are multiple optional properties. For these, you may choose to perform a "full" Upgrade, or you may choose to upgrade only some of the variations.

## Generate Useful, Informative, and Actionable error messages
Every good error message is a customer report/issue that we don't have to handle!

We have the lovely AlertCollector that makes it super easy to tell customers what went wrong. Please exploit this system to make the error experience as pleasant for them as you can.

## Testing
Tests are extremely important in an "open" project like this!
You really don't want some other engineer to break the Upgrader that you spent so much time making.

Consider **starting** your contribution by writing at least a "happy path" test for your Upgrader.
This will actually accelerate your development, and at least protects that much of your work from future engineers ;).

### How to add a test
It should be sufficient to add a "Convert" test; there are plenty of examples to use as templates in the project. To make one of these tests:
1) Create an ADF Pipeline that includes the Activity or Dataset that you want to Upgrade.
2) Please, give this Pipeline a very descriptive name, and try to maintain the current naming convention.
3) Download the support file and move that file into the TestFiles/AdfSupportFiles folder.
4) Make a copy of the ConvertEmptyPipeline.json test file and name the copy "Convert<your pipeline name>.json".
5) Open your new test config file and replace the "adfSupportFile" field with the name of your support file.
6) Go to the `ConvertToFabricPipeline_Test()` test and add a DataRow for your test config file.
7) You can run the test now to verify that it fails.
8) Create a Fabric Pipeline that you consider to have the same behavior as the ADF Pipeline.
9) From the Fabric Pipeline's JSON and your understanding of what your Upgrader does, fill in the "expectedResponse" field in the test config.
10) Fix the code until the test passes ;).

### What sorts of things to test
You don't need to support _every_ variation of an Activity or Dataset, but, if there are variations that you don't support:
1) Your code should check for this variation and generate a Permanent Alert.
2) You should have a test that demonstrates that the FabricUpgrader will fail when this variation is present.

# Adding a LinkedService Upgrader
A LinkedService Upgrader is actually one of the easiest to add, because this kind of Upgrader doesn't actually do much.

Let's walk through the process of creating an Upgrader for a **Foo** LinkedService.

## Add the new Upgrader class
1) Add a new file, **Foo**LinkedServiceUpgrader.cs in the Upgraders/LinkedServiceUpgraders folder.
2) If your new LinkedService uses a ConnectionString (and most currently do?), then you can just copy TemplateConnectionStringLinkedServiceUpgrader.cs to get started, and then fix up the names of the class (and the copyright comment at the top).
3) In LinkedServiceUpgrader.cs, add "**Foo**" to the strings in the LinkedServiceTypes at the top of this file.
4) In LinkedServiceUpgrader.cs, add a new case to the `switch` statement in the `CreateLinkedServiceUpgrader()` method.

## Finish your LinkedService Upgrader
There are only a few things that a LinkedService Upgrader needs to do:
1) Validate that it does not contain an Expression in certain parts of its connectionString.
2) Build a connectionHint that the Export stage will return to the user if the user has not added a Resolution for this LinkedService.

The template file shows some examples of both.
Note that if a Dataset uses a property from the connectionString, then it might be okay for that connectionString property to be an Expression.

If your LinkedService does NOT use a connectionString, then you can still start with the template, but tweak it to acquire a few properties from the ADF LinkedService's JSON.

## Add the corresponding Dataset Upgrader(s)
Typically, a LinkedService has one or more DatasetUpgraders that use it. For example, the Binary Dataset, the Json Dataset, the DelimitedText Dataset, etc., all use the AzureBlobStorage LinkedService.

In order to include a LinkedService in your Pipeline, you will need to add at least one of these DatasetUpgraders.

# Adding a Dataset Upgrader
A quick review: In ADF, Datasets are "first-class" Artifacts and Activities reference Datasets; in Fabric, however, Datasets appear only as `datasetSettings` in an Activity.

Therefore, a DatasetUpgrader's job is to construct a `datasetSettings` property for the Activity that includes it. For uniformity, each DatasetUpgrader's `EvaluateSymbol("datasetSettings")` calls `BuildDatasetSettings()`. Inspect the current Dataset Upgraders for examples of `BuildDatasetSettings()`.

Some Datasets have all the properties that they need to build a `datasetSettings`, and `BuildDatasetSettings()` just copies those properties from the ADF JSON to the Fabric JSON. The JsonDatasetUpgrader is a good example of this.

Other Datasets need to grab at least one property from its LinkedService. The AzureSqlTableDatasetUpgrader is an example of this: The `datasetSettings` includes a `database` property that is extracted from the Dataset's LinkedService. You may need to go back to the LinkedService Upgrader and add code that handles this EvaluateSymbol() call (see AzureSqlDatabaseLinkedServiceUpgrader for an example, and _do_ read the comments).

A useful tactic here is to create an ADF Pipeline that uses this Dataset and a Fabric Pipeline that has the same behavior, and then compare the ADF Dataset JSON to the `datasetSettings` property of the corresponding Fabric Activity. This should provide enough guidance to determine the correct copy operations.

Let's walk through the process of creating an Upgrader for a **Bar** Dataset.

## Add the new Upgrader class
1) Add a new file, **Bar**DatasetUpgrader.cs in the Upgraders/DatasetUpgraders folder. You might want to copy-paste-tweak an existing DatasetUpgrader.
2) In DatasetUpgrader.cs, add "**Bar**" to the strings in the DatasetTypes at the top of this file.
3) In DatasetUpgrader.cs, add a new case to the `switch` statement in the `CreateDatasetUpgrader()` method.

## Finish your Dataset Upgrader
Add to the `requiredAdfProperties` list the property paths for properties that must not be null.

In `BuildDatasetSettings()`, copy the properties from the Dataset JSON to the datasetSettings Symbol.

If your datasetSettings requires a property from its LinkedService, see AzureSqlTableDatasetUpgrader for an example.

# Adding an Activity Upgrader
Each Activity Upgrader is going to be special, each in its own special way.

To get the ball rolling, the FabricUpgrader has a few "starter-pack" Activities, to provide examples of how to upgrade different kinds of Activities.
1) The WaitActivityUpgrader upgrades the simplest of all activities.
2) The IfConditionActivityUpgrader upgrades an Activity that has "sub-Activities," and shows how to use the ActivityWithSubActivitiesUpgrader. Start here for Activities like Switch and Until and ForEach.
3) The ExecutePipelineActivityUpgrader changes the "type" of an Activity: the ADF Activity is "ExecutePipeline," but the Fabric Activity is "InvokePipeline." (This type change happens when the constructor calls the base constructor).
4) The ExecutePipelineActivityUpgrader also upgrades an Activity that depends on another Pipeline.
5) The WebActivityUpgrader upgrades an Activity that directly depends on a Fabric Connection.
6) The CopyActivityUpgrader upgrades an Activity that depends on a Dataset, directly depends on Fabric Connections (for Staging and Log), and tweaks a few properties after copying.

Hopefully, these starter Activities will contain a useful example for your Activity Upgrader!

Let's walk through the process of creating an Upgrader for a **Zig** Activity.

## Add the new Upgrader class
1) Add a new file, **Zig**ActivityUpgrader.cs in the Upgraders/ActivityUpgraders folder. You might want to copy-paste-tweak an existing ActivityUpgrader.
2) In ActivityUpgrader.cs, add "**Zig**" to the strings in the ActivityTypes at the top of this file.
3) In ActivityUpgrader.cs, add a new case to the `switch` statement in the `CreateActivityUpgrader()` method.

## Finish your new Activity Upgrader
First, remember to set correctly the Activity Type in the call to the `base` constructor.

The [Design overview for Contributors](https://github.com/microsoft/FabricUpgrade/wiki/Design-overview-for-Contributors) provides guidance about what each of the "primary" Upgrader methods need to do. Existing Activity Upgraders might provide further guidance.

## Upgrading only a subset of Activity variations
Here's an example: The Lookup Activity has several variations: It uses one set of properties when inspecting a Blob store, and a different set of properties when inspecting an Azure SQL Database, and probably other properties for other kinds of Datasets.

You might not want to support _all_ of these variations right now, so how can you contribute _something_ without having to contribute _everything_?

Maybe it's not that you don't _want_ to support all these variations. Maybe you just cannot! If you don't have a Snowflake account, then it's pretty hard to make an ADF Pipeline that uses a Snowflake Dataset or LinkedService.

There aren't any examples of this yet, but here's how you might do this. Let's say you want to add an Upgrader for the Lookup Activity, but only when its source type is "JsonSource."
1) Add a new LookupActivityUpgrader class, but model it as a _base_ class with a static factory function, `CreateLookupActivityUpgrader()`. This class will work like the ActivityUpgrader class: a protected constructor, a static factory function, and some common functionality.
2) Add a new UnsupportedLookupActivityUpgrader that derives from LookupActivityUpgrader. This class behaves like UnsupportedActivityUpgrader, but generates a Warning that tells the user it cannot upgrade this Activity because of its source type. This class makes a "stub" activity and generates a useful and informative error message. We like useful and informative error messages.
3) Add a new JsonSourceLookupActivityUpgrader that derives from LookupActivityUpgrader.
4) Adjust JsonSourceLookupActivityUpgrader to handle only this kind of Lookup Activity. This is the Upgrader that you are contributing.
5) In `LookupActivityUpgrader.CreateLookupActivityUpgrader()`, find the source type at "typeProperties.source.type" and create the appropriate Upgrader.
6) If the source type is "JsonSource," then create a JsonSourceLookupActivityUpgrader.
7) Otherwise, create an UnsupportedLookupActivityUpgrader.
8) In ActivityUpgrader, if the Activity type is "Lookup", then return `LookupActivityUpgrader.CreateLookupActivityUpgrader()`.

Basically, you'll just be building another "layer" of Upgrader selection that lets you upgrade only as much as you want.

