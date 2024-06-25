# How to upgrade an ADF Pipeline
## Prepare your environment
### Make sure that you have the right PowerShell installed.
You need to have installed on your machine PowerShell 7.4.2 (or higher) for x64.

If you do not have this installed, go here: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4 and follow the instructions you find there. I found this section: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4#installing-the-msi-package to be the most straightforward. Make sure that you select the x64 version.

### Install and import the FabricUpgrade module.
Open a PowerShell 7 (x64) shell: Click the "Search" and start typing "PowerShell 7" until you see:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/8744d3fb-40d6-4e2c-88ac-563ab32ea4c9)

and click on that. You may want to right-click and select "Run as administrator."

In your PowerShell, type

`Install-Module Microsoft.FabricUpgrade -Repository PSGallery -SkipPublisherCheck`

When that finishes, type

`Import-Module Microsoft.FabricUpgrade`

If this complains about signing or such, type:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

(You may need to be an administrator to do this).

And try again.

### Check your installation
In PowerShell, type

`Get-Command -Module Microsoft.FabricUpgrade`

and you should see:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/7ca8f3d8-e893-430a-8c98-24c8d9939816)


## Export the pipeline from ADF
1) Open ADF Studio.
2) Select the pipeline you wish to upgrade.
3) Hover over the name of the pipeline in the left pane.

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/412edfc3-f142-437b-94ea-75cccaae97dc)

4) Click on the three dots that appear to the right of the pipeline name. A menu will pop-up.

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/642c9647-5170-4739-aa1a-7fd65bb8ee03)

5) Select "Download support files"
6) ADF Studio will download a file into your "Downloads" folder. The file will be named `<your pipeline name>_support_live.zip`.
7) You can leave the file there, or you can move it to another folder.

## Check out the tutorial!
The next section will tell you the final form of using this tool, but you can walk through it more gently if you follow the tutorial in the FabricUpgrade Wiki: (TODO)

## Collect useful information from your Fabric workspace
1) Open a blank text document, into which you will be copying some information from your workspace.
2) Open Microsoft Fabric UX and navigate to your Data Factory workspace.

### Note your region
Your workspace is in in a **region** like `daily`, `dxt`, `msit`, or `prod`.
Do make a note this region; you'll need this information later.

### Find your workspace ID - Not "My Workspace"
If you have selected the "My Workspace," then you will need to work pretty hard to get your workspace ID.
The URL will include ".../groups/me/..." and that is not useful at all.
See a little further down for the fun.

If you have made or are using a different workspace, then the URL will include ".../groups/<GUID>/...".

That GUID is your workspace ID.

Copy that GUID to your blank text document.

### Find your workspace ID for "My Workspace"
If you are using "My Workspace," then you will need to follow these steps.
1) In the browser, open your Data Factory Workspace.
2) Hit F12 to open your developer pane.
3) Select the "Network" tab.
4) In the Filter field, enter "folder/me".
5) Refresh the page.
6) Select the message that appears (it may just say, "me").
7) Select the "Response" tab for the message.
8) In that tab, search for "externalWorkspaces".
9) Look for the "objectId" field in that JSON block.
10) I _think_ that's your workspace ID.
11) Copy that GUID into your blank text document.

If there's a better way to do this, let me know!


### Get an Access Token
There should be a better way to do this.
Perhaps, someday, there will be.

1) When Fabric UX is showing your Data Factory Workspace, open the developer pane (e.g., F12).
2) Click the "Console" tab in the developer pane.
3) Next to the ">" prompt, type `powerBIAccessToken` and hit Enter.
4) Copy the access token: Hover over the string, right-click, and select "Copy string value."

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/6435fb6c-db81-4d93-a655-9272608d12ff)

5) Paste this value into your blank text document.
6) Note that this Access Token will expire after an hour or so; when it does so, you'll need to repeat these steps.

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
      "key": "<ADF LinkedService Name",
      "value": "<Fabric Connection Id"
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


