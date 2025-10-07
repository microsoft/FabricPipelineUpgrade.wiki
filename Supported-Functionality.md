
# Unsupported Functionality
If an Activity isn’t available in Fabric, the Fabric Upgrader can’t upgrade it.

Global configuration and parameters aren’t supported.

`pipeline().Pipeline` isn’t supported yet.

# Supported Datasets and Linked Services
## Currently Supported
- Blob: JSON, Delimited Text, and Binary formats
- Azure SQL Database
- ADLS Gen2: JSON, Delimited Text, and Binary formats
- Azure Function: Function app URL
- Azure Cosmos DB for NoSQL (Azure Cosmos DB v2)

## Next in Priority
- Other Blob file formats (Avro, etc.)
- SQL Server (non-Azure)

# Supported Activities
## Currently Supported
- CopyActivity for supported datasets
- ExecutePipeline (converted to Fabric InvokePipeline Activity)
- IfCondition
- Wait
- Web
- SetVariable
- Azure Function
- ForEach
- Lookup
- Switch
- SqlServerStoredProcedure
- WebHook
- Fail
- Synapse Notebook
- Azure Data Explorer (KQL on Fabric)
