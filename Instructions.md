# How to upgrade an ADF Pipeline
## Check out the Tutorial!
If this is your first Upgrade, do consider enjoying the Tutorial: https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial.

## Prepare your environment
See https://github.com/microsoft/FabricUpgrade/wiki/Preparing-your-environment-to-Upgrade

## Export the pipeline from ADF
See https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Export-a-Pipeline-from-ADF-Studio

## Collect useful information from your Fabric workspace
You're going to need to collect a bunch of random gibberish for use later, so open a blank text document.
You'll be copying some information from your workspace into this document.

Open Microsoft Fabric UX and navigate to your Data Factory Workspace.

### Note your region
Your workspace is in a **region** like `daily`, `dxt`, `msit`, or `prod`.
Do make a note this region; you'll need this information later.

If you don't know what this means, then your region is `prod`. Since `prod` is the default value, you _won't_ need this information later ;).

### Find your workspace ID
See https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Find-your-Fabric-Workspace-ID

Paste your Fabric Workspace ID into your blank text document.

### Get an Access Token
See https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Get-a-Fabric-Access-Token

Paste this Access Token value into your blank text document.

Note that this Access Token will expire after an hour or so; when it does so, you'll need to repeat these steps.

## It's time to Upgrade
Go to the folder where you left your support file, right-click on the file, and select "Copy as path".
Copy that into your blank text document.

Now, you're ready to Upgrade!

1) In your PowerShell window, type
```
Import-AdfSupportFile -sf "<path to your support file>" | ConvertTo-FabricResources | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token <token>
```
2) If you need to include "Resolutions," (covered in the Tutorial and discussed below), then you can type
```
Import-AdfSupportFile -sf "<path to your support file>" | ConvertTo-FabricResources | Import-FabricResolutions -ResolutionsFilename "<path to your resolutions file>" | Export-FabricResources -Region <region> -Workspace <workspaceId> -Token <token>
```
3) If your Region is `prod`, then you can omit that parameter; `prod` is the default value.
4) Ta da.

The Fabric Upgrade fails, then the PowerShell script will show you the reason.
The "details" in the response should be helpful.
(If this is a Resolutions failure, then, see below).

## The Resolutions file
The FabricUpgrader cannot (currently) upgrade an ADF LinkedService to a Fabric Connection.
Therefore, you will need to help by making the Fabric Connection(s) yourself and telling the FabricUpgrader which Fabric Connection correlates to which ADF LinkedService.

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

If a Fabric Upgrade fails because the Upgrader needs one or more Resolutions, then you will need to open your Resolutions file, add the new Resolution entries, and try again.

The `connectionHint` property of the Alert (see below) will show you what the ADF LinkedService "does," and its `template` property will show you how your new Resolution should appear.

### How to get the GUID for your connection
1) Click on the "gear" in the upper right and select "Manage connections and gateways."
2) If you don't see this menu item, then you need to click on the _other_ gear.
3) Create a new connection, if you need to do so.
4) Select your connection. Three dots will appear:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/22c3cb28-1988-4e01-af7c-e928d8408d24)

5) Click the three dots and select "Settings" from the popup menu:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/1d06afc0-6e5e-4a05-a7a8-5615b94cef9c)

6) From the popup pane, copy the "Connection ID":

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/3be85c25-c65f-491e-a88c-7dbb787d17a5)

### Credential Connection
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

### A Web v2 Connection
The ADF Web and WebHook Activities directly name the URL of the web activity, but Fabric requires/allows you to use a Fabric Connection to make the URL.

If you want to Upgrade an ADF Pipeline that includes a Web or WebHook Activity, then you will need to create/find a Web v2 Fabric Connection and include its GUID in your Resolutions file.

To make a Web v2 Connection:
1) Click on the "gear" in the upper-right and select "Manage connections and gateways".
2) If you don't see this menu item, then you need to click on the _other_ gear.
3) Create a new connection by selecting the "Connections" tab and clicking the "+ New" on the top of the screen:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/d98f4967-821a-46ac-be02-758596559d0a)

4) In the New Connection pane that appears: give your connection a name, select `Web v2` as the "Connection Type", fill in the Hostname and the authorization, and click Create:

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


