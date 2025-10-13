
Alongside the [currently supported datasets and linked services](https://review.learn.microsoft.com/en-us/fabric/data-factory/migrate-pipelines-powershell-upgrade-module-for-azure-data-factory-to-fabric?branch=pr-en-us-10670#currently-supported-datasets-and-linked-services) and [currently supported activities](https://review.learn.microsoft.com/en-us/fabric/data-factory/migrate-pipelines-powershell-upgrade-module-for-azure-data-factory-to-fabric?branch=pr-en-us-10670#currently-supported-activities), the following limitations apply:

If an Activity isn’t [available in Fabric](https://review.learn.microsoft.com/en-us/fabric/data-factory/compare-fabric-data-factory-and-azure-data-factory), the Fabric Upgrader can’t upgrade it.
Global configuration and parameters aren’t supported.
pipeline().Pipeline isn’t currently supported.


# Currently supported datasets and linked services
Blob: JSON, Delimited Text, and Binary formats
Azure SQL Database
ADLS Gen2: JSON, Delimited Text, and Binary formats
Azure Function: Function app URL


# Currently supported activities
CopyActivity for supported datasets  
ExecutePipeline (converted to Fabric InvokePipeline Activity)  
IfCondition  
Wait  
Web    
SetVariable  
Azure Function  
ForEach  
Lookup  
Switch  
SqlServerStoredProcedure  