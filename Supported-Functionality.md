
Alongside the currently supported datasets and linked services and currently supported activities, the following limitations apply:

If an Activity isn’t [available in Fabric](https://review.learn.microsoft.com/en-us/fabric/data-factory/compare-fabric-data-factory-and-azure-data-factory), the Fabric Upgrader can’t upgrade it.
Global configuration and parameters aren’t supported.
pipeline().Pipeline isn’t currently supported.


# Currently supported datasets and linked services
* Blob: JSON, Delimited Text, and Binary formats  
* Azure SQL Database  
* ADLS Gen2: JSON, Delimited Text, and Binary formats  
* Azure Function: Function app URL  
* Azure Cosmos DB for NoSQL (Azure Cosmos DB v2)  


# Currently supported activities
* CopyActivity for supported datasets  
* ExecutePipeline (converted to Fabric InvokePipeline Activity)  
* IfCondition  
* Wait  
* Web  
* SetVariable  
* Azure Function   
* ForEach  
* Lookup  
* Switch  
* SqlServerStoredProcedure  
* WebHook  
* Fail  
* Synapse Notebook  
* Azure Data Explorer (KQL on Fabric) 