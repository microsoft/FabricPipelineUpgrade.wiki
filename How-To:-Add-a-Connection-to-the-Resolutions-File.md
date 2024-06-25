If you have a Fabric Connection, and you would like to use that in an Upgraded Pipeline, then you will need to add that Connection's ID to the Resolutions file for the Upgrader.

You _probably_ wound up here because an Alert told you to add a Resolution. Luckily for you, that same Alert told you what kind of Connection to make, and even provided to you a "template" for adding a new Resolution to your Resolutions file.
```
 {
    "state": "Failed",
    "alerts": [
      {
        "severity": "RequiresUserAction",
        "details": "Please use the hint and template to create/find a new connection and add its ID to your resolutions.",
        "connectionHint": {
          "linkedServiceName": "rodenkewsql",
          "connectionType": "AzureSqlDatabase",
          "datasource": "rodenkew-sql-server.database.windows.net",
          "template": {
            "type": "LinkedServiceToConnectionId",
            "key": "rodenkewsql",
            "value": "<Fabric Connection ID>"
          }
        }
      }
    ],
    "resolutions": [],
    "result": {}
  }
```

First, you will need to get the Fabric Connection ID.

Then, you will need to add a Resolution item to your Resolutions file, to tell FabricUpgrade which LinkedService should map to this Connection.

# Get the GUID for your connection
1) Open your Data Factory Workspace in Fabric UX.
2) Click on the "gear" in the upper right and select "Manage connections and gateways."

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/8cb5514f-5da7-44d0-9b8e-e39d2c0da621)

3) If you don't see this menu item, then you need to click on the _other_ gear.
4) Create a new connection, if you need to do so. Inspect the `connectionHint` for information about the type of Connection to create, and the data source to use.
5) Hover over your connection. Three dots will appear:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/22c3cb28-1988-4e01-af7c-e928d8408d24)

5) Click the three dots and select "Settings" from the popup menu:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/1d06afc0-6e5e-4a05-a7a8-5615b94cef9c)

6) From the popup pane, copy the "Connection ID":

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/3be85c25-c65f-491e-a88c-7dbb787d17a5)

# Add this Connection to your Resolutions file

In the Alert that brought you here, there is a "template" property:
```
          "template": {
            "type": "LinkedServiceToConnectionId",
            "key": "rodenkewsql",
            "value": "<Fabric Connection ID>"
          }
```
Copy that template (not the word "template;" just everything after it in the braces), replace `<Fabric Connection ID>` with, of course, your Fabric Connection ID, and add that new Resolution item to your Resolutions file.
```
[
   ...,
   {
      "type": "LinkedServiceToConnectionId",
      "key": "rodenkewsql",
      "value": "f1ea9d46-85dc-4eb7-b3d4-53bbe9db10f7"
   }
]
```
