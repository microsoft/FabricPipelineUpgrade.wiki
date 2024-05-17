# Unsupported Functionality
If an Activity does not exist in Fabric, then the Fabric Upgrader does not support its Upgrade.

Dataset parameters are not (yet!) supported.

LinkedService parameters are not supported, and there is no intention to support them.

Global Configuration/Parameters are not supported.

`pipeline().Pipeline` is not a supported pipeline property.

# Supported Datasets
## Currently supported
ADLS Gen2 - JSON and Binary formats.

Blob - JSON and Binary formats.

Azure SQL Database.

## Intend to support for M0
SQL Database

# Supported Activities
## Currently supported
AppendVariable

CopyActivity for the supported Datasets

ExecutePipeline (deprecated Form and new Form)

ForEach

If

Lookup (for supported Datasets)

SetVariable

SqlServerStoredProcedure (for Azure SQL Database)

Switch

Until

Wait

Web

## Intend to support for M0

GetMetadata
