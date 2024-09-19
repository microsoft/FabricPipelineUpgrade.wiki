# Unsupported Functionality
If an Activity does not exist in Fabric, then the Fabric Upgrader does not support its Upgrade.

Global Configuration/Parameters are not supported.

`pipeline().Pipeline` is not (yet) a supported pipeline property.

# Supported Datasets and LinkedServices
## Currently supported

Blob - JSON, Delimited Text, and Binary formats.

Azure SQL Database.

ADLS Gen 2 - JSON, Delimited Text, and Binary formats.

## Highest priority to add

Other Blob file formats (Avro, etc.)

SQL Server (not Azure)
# Supported Activities
## Currently supported

CopyActivity for the supported Datasets

ExecutePipeline (is converted to the Fabric InvokePipeline Activity)

IfCondition

Wait

Web

SetVariable

## Highest priority to add

Lookup

SqlServerStoredProcedure

GetMetadata

ForEach
