So, you want to add an Upgrader!

It's dangerous to go alone! Take this.

# Some general guidelines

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
6) Go to the `ConvertToFabricPipeline_Test()` test and add your test config file to the DataRows for that test.
7) You can run the test now to verify that it fails.
8) Create a Fabric Pipeline that you consider to have the same behavior as the ADF Pipeline.
9) From the Fabric Pipeline's JSON and your understanding of what your Upgrader does, fill in the "expectedResponse" field in the test config.
10) Fix the code until the test passes ;).

### What sorts of things to test
You don't need to support _every_ variation of an Activity or Dataset, but, if you don't support some variation:
1) Your code should check for this variation and generate a Permanent Alert.
2) You should have a test that demonstrates that the FabricUpgrader will fail when this variation is present.

# Adding a LinkedService Upgrader
A LinkedService Upgrader is actually one of the easiest to add, because this kind of Upgrader doesn't actually do much.

Let's walk through the process of creating an Upgrader for a Foo LinkedService.

## Add the new Upgrader class
1) Add a new file, FooLinkedServiceUpgrader.cs in the Upgraders/LinkedServiceUpgraders folder.
2) If your new LinkedService uses a ConnectionString (and most currently do?), then you can just copy TemplateConnectionStringLinkedServiceUpgrader.cs to get started, and then fix up the names of the class (and the copyright comment at the top).
2) In LinkedServiceUpgrader.cs, add "Foo" to the strings in the LinkedServiceTypes at the top of this file.
3) In LinkedServiceUpgrader.cs, add a new case to the `switch` statement in the `CreateLinkedServiceUpgrader()` method.

## Adjusting your LinkedService Upgrader
There are only a few things that a LinkedService Upgrader needs to do:
1) Validate that it does not contain an Expression in certain parts of its connectionString.
2) Build a connectionHint that the Export stage will return to the user if the user has not added a Resolution for this LinkedService.

The template file shows some examples of both.
Note that if a Dataset uses a property from the connectionString, then it might be okay for that connectionString property to be an Expression.

# Adding a Dataset Upgrader


# Adding an Activity Upgrader



