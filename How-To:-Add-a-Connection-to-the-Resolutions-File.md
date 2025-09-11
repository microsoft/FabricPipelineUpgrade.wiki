
The FabricUpgrader can’t upgrade an ADF **LinkedService** to a Fabric **Connection** on its own.  
You’ll need to:

1. Create the Fabric Connection(s) yourself.
2. Tell FabricUpgrader which Connection replaces each LinkedService.
3. Make sure the Fabric Connection can access the expected resources before you run the upgrade.

---

Let's call this file for ADF LinkedServices to Fabric Connection IDs mapping as **Resolutions.json.**

### Steps:
1. Create a file named `Resolutions.json`.
2. Add an array of **Resolution** objects.
3. Each object must include:
   - `type`: Usually LinkedServiceToConnectionId
   - `key`: The name of the ADF LinkedService.
   - `value`: The GUID of the Fabric Connection.

### Basic Format
```
[
  {
    "type": "LinkedServiceToConnectionId",
    "key": "<ADF LinkedService Name>",
    "value": "<Fabric Connection ID>"
  }
]

```
## When to use other Resolution types
Depending on the activities in your ADF pipeline, you might add more mappings:

#### ExecutePipeline activity
Use: CredentialConnectionId (see tool guidance for the exact format your scenario requires).

#### Web or WebHook activity
Use: UrlHostToConnectionId.

#### Have an existing Fabric Connection in an upgraded pipeline
Add that Connection’s ID to your Resolutions.json so the Upgrader can reference it.

---
## Example alert and how to use it
You likely found this page because an Alert asked you to add a Resolution. That Alert also tells you what kind of Connection to create and gives you a template:
```
 {
    "state": "Failed",
    "alerts": [
      {
        "severity": "RequiresUserAction",
        "details": "Please use the hint and template to create/find a new connection and add its ID to your resolutions.",
        "connectionHint": {
          "linkedServiceName": "mysqlls",
          "connectionType": "AzureSqlDatabase",
          "datasource": "my-sql-server.database.windows.net",
          "template": {
            "type": "LinkedServiceToConnectionId",
            "key": "mysqlls",
            "value": "<Fabric Connection ID>"
          }
        }
      }
    ],
    "resolutions": [],
    "result": {}
  }
```
### What action should you take:

Create or find a Fabric Connection of type AzureSqlDatabase that points to
* my-sql-server.database.windows.net.
* Copy that Connection’s ID.
* Add a Resolution to your Resolutions.json using the template, replacing <Fabric Connection ID> with the actual GUID.


# Get the GUID for your connection
1. Open your Data Factory workspace in Fabric.
1. Select the gear icon in the upper-right corner, then choose Manage connections and gateways.

<img width="400" height="878" alt="Workspace_Settings" src="https://github.com/user-attachments/assets/b35c694c-7031-4b04-a0fb-0920eb78503b" />

1. If needed, create a new connection. Use the connectionHint in your alert to check the connection type and data source.

<img width="1105" height="520" alt="Create_new_connection" src="https://github.com/user-attachments/assets/ff7ce6c7-8b3a-4f5f-9c16-2a6c2b91ae48" />

1.  Hover over your connection. Three dots will appear:

1. Click the three dots and select "Settings" from the popup menu:

<img width="1043" height="273" alt="Connection_Settings" src="https://github.com/user-attachments/assets/1956cc4e-05ad-464d-b6aa-4a7fc1cb6ba1" />

1.  From the popup pane, copy the "Connection ID":

<img width="490" height="616" alt="Copy_ConnectionID" src="https://github.com/user-attachments/assets/7fb3c1c0-350a-452e-9c67-9b0e411e1b32" />


# Add this Connection to your Resolutions file

Your alert includes a template property like this:
```
          "template": {
            "type": "LinkedServiceToConnectionId",
            "key": "mysqlls",
            "value": "<Fabric Connection ID>"
          }
```
Do this:

1. Copy everything inside the braces (not the word template).
1. Replace <Fabric Connection ID> with your actual GUID.
1. Add the object to your Resolutions.json file.
```
[
   ...,
   {
      "type": "LinkedServiceToConnectionId",
      "key": "mysqlls",
      "value": "f1ea9d46-85dc-4eb7-b3d4-xxxxxxxx"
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

