# Unsupported Functionality
If an Activity does not exist in Fabric, then the Fabric Upgrader does not support its Upgrade.

Global Configuration/Parameters are not supported.

`pipeline().Pipeline` is not a supported pipeline property.

# Supported Datasets
## Currently supported

Blob - JSON and Binary formats.

Azure SQL Database.

# Supported Activities
## Currently supported

CopyActivity for the supported Datasets

ExecutePipeline (is converted to the Fabric InvokePipeline Activity)

If

Wait

Web
