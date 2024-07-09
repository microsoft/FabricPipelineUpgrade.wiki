# Unsupported Functionality
If an Activity does not exist in Fabric, then the Fabric Upgrader does not support its Upgrade.

Global Configuration/Parameters are not supported.

`pipeline().Pipeline` is not (yet) a supported pipeline property.

# Supported Datasets and LinkedServices
## Currently supported

Blob - JSON and Binary formats.

Azure SQL Database.

# Supported Activities
## Currently supported

CopyActivity for the supported Datasets

ExecutePipeline (is converted to the Fabric InvokePipeline Activity)

IfCondition

Wait

Web

## Highest priority to add

SetVariable

Lookup

SqlServerStoredProcedure

GetMetadata

ForEach
