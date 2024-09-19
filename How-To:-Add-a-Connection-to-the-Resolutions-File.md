The FabricUpgrader cannot (currently) upgrade an ADF LinkedService to a Fabric Connection.
Therefore, you will need to help by making the Fabric Connection(s) yourself and telling the FabricUpgrader which Fabric Connection it should use to replace which ADF LinkedService.

Please make sure that the Fabric Connection can access the expected resources.

To do this, you will need to create a `Resolutions.json` file (you can name this whatever strikes your fancy).

The contents of your Resolutions.json file will look like this:
```
[
   {
      "type": "LinkedServiceToConnectionId",
      "key": "<ADF LinkedService Name>",
      "value": "<Fabric Connection Id>"
   },
   ...
]
```

Note that this is an array of Resolution objects, and each object must include the `type`, `key`, and `value` fields.
The `type` will typically be `"LinkedServiceToConnectionId"`. The `key` is the name of the **ADF** LinkedService. The `value` is the GUID of the **Fabric** Connection.

Other `type`s can appear in a Resolution item.
1) If you are Upgrading an ADF Pipeline with an ExecutePipeline Activity, then you will need a `CredentialConnectionId` Resolution (see below).
2) If you are Upgrading an ADF Pipeline with a Web or WebHook Activity, then you will need a `UrlHostToConnectionId` Resolution (see below).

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

Then, you will need to add a Resolution item to your Resolutions file, to tell FabricUpgrade Connection to use when replacing which LinkedService.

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
# Credential Connection
If you intend to upgrade an ADF ExecutePipeline Activity, then you will need to add a `"CredentialConnectionId"` to your Resolutions.
Use the Fabric UX to create/find a Credential Connection:
1) Click on the "gear" in the upper-right and select "Manage connections and gateways".
2) If you don't see this menu item, then you need to click on the _other_ gear.
3) Create a new connection by selecting the "Connections" tab and clicking the "+ New" on the top of the screen:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/d98f4967-821a-46ac-be02-758596559d0a)

4) In the New Connection pane that appears: give your connection a name, select `Fabric Data Pipelines` as the "Connection Type", and click the "Edit credentials" link:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/375aa2c7-f3d0-486e-952e-e95d251be1f4)

5) When a browser window pops up, select your account.
6) Now the New Connection pane will look like this:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/f87dfa8d-b9ca-4410-8dfd-cb431ce8c2ca)

7) Click "Create".
8) The New Connection pane will be replaced by a Settings pane. Copy the Connection ID:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/7e358815-9ef3-4997-bc90-6e074e5293a4)

9) Paste that Connection GUID into the Resolution in your Resolutions file:

```
{
  "type": "CredentialConnectionId",
  "key": "user",
  "value": "<GUID of your Credential Connection>"
}
```

# A Web v2 Connection
The ADF Web and WebHook Activities include the full URL in the Activity, but Fabric requires (allows!) you to use a Fabric Connection and a relative URL.

If you want to Upgrade an ADF Pipeline that includes a Web or WebHook Activity, then you will need to create/find a Web v2 Fabric Connection and include its GUID in your Resolutions file.

Note that the Upgrader currently supports only replacing the Host Name with a Connection ID, so "https://contoso.com/admin/organize" will become a Connection to "https://contoso.com" and a relative URL of "/admin/organize". It really might be quite useful to create a Connection that specifies "https://contoso.com/admin" and use that Connection. Consider contributing exactly such an improvement!

To make a Web v2 Connection:
1) Click on the "gear" in the upper-right and select "Manage connections and gateways".
2) If you don't see this menu item, then you need to click on the _other_ gear.
3) Create a new connection by selecting the "Connections" tab and clicking the "+ New" on the top of the screen:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/d98f4967-821a-46ac-be02-758596559d0a)

4) In the New Connection pane that appears, give your connection a name, select `Web v2` as the "Connection Type", fill in the Hostname and the authorization, and click Create:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/d1177124-75c6-4a6b-8676-e8cb5beac60b)

5) The New Connection pane will be replaced by a Settings pane.
6) Copy the Connection ID and paste that Connection GUID into the Resolution in your Resolutions file:

```
{
  "type": "UrlHostToConnectionId",
  "key": "<The Hostname you used when creating the Connection>",
  "value": "<GUID of your Credential Connection>"
}
```

