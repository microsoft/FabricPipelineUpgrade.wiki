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

### Check you installation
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

## Import the pipeline into Fabric
1) Open Microsoft Fabric UX and navigate to your workspace.
2) If you do not have Windows PowerShell 7 (x64), then you will need to download and install it: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4
3) Open a Windows PowerShell 7 (x64) terminal **AS ADMIN**.
4) In order to run the PowerShell script later, you will need to `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.
5) Open a text document. You don't need to name it or save it; just open it.
6) Copy the contents of "FabUp.txt" into that new text document.
7) Replace the `cluster` with the cluster that holds your workspace and `workspace` option values with your workspaceId.
8) In Fabric UX, open the developer pane (e.g., F12).
9) Click the "Console" tab in the developer pane.
10) Next to the ">" prompt, type `powerBIAccessToken` and hit Enter.
11) Copy the access token: Hover over the string, right-click, and select "Copy string value."

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/6435fb6c-db81-4d93-a655-9272608d12ff)


12) Return to your text document and replace `fabricToken` option value with the access token you just copied.
13) Now, copy the entire contents of your text document.
14) Return to your PowerShell terminal and paste the command line there.
15) You can include the `-resolutionsFilename` in your command line if you wish. If you don't, then the PowerShell script will prompt you to select one. Please select the copy you created earlier, not the original one.
16) The PowerShell script will pop up a File Explorer that allows you to select the file you would like to upgrade.
17) Select the file you recently downloaded from ADF (`<your pipeline name>_support_live.zip`).
18) Ta da.

The Fabric Upgrade fails, then the PowerShell script will show you the reason.
The "details" in the response should be helpful.
(Unless it's a Resolutions failure; then, see below).

## The Resolutions file
The FabricUpgrader cannot (currently) upgrade an ADF LinkedService to a Fabric Connection.
Therefore, you will need to help by making the Fabric Connection(s) yourself and telling the FabricUpgrader which Fabric Connection correlates to which ADF LinkedService.

To do this, you will need to create a `Resolutions.json` file. You can start with the example included in this project.

Note that this is an array of Resolution objects, and each object must include the `type`, `key`, and `value` fields.
The `type` will typically be `"LinkedServiceToConnection"`. The `key` is the name of the **ADF** LinkedService. The `value` is the GUID of the **Fabric** Connection.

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
If you intend to upgrade an ADF ExecutePipeline Activity, then you will need to add a "CredentialConnection" to your Resolutions.
Use the Fabric UX to create/find a CredentialConnection:
1) Click on the "gear" in the upper-right, and select "Manage connections and gateways".
2) If you don't see this menu item, then you need to click on the _other_ gear.
3) Create a new connection by selecting the "Connections" tab and clicking the "+ New" on the top of the screen:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/67c3f012-222f-4719-970f-c56eab8b05df)

4) In the New Connection pane that appears, fill out the fields as shown, and then click the "Edit credentials" link:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/aa73ce7b-122d-4780-b9b5-50a7b8efd1b0)

5) When a browser window pops up, select your account.
6) Now the New Connection pane will look like this:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/f87dfa8d-b9ca-4410-8dfd-cb431ce8c2ca)

7) Click "Create".
8) The New Connection pane will be replaced by a Settings pane. Copy the Connection ID:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/7e358815-9ef3-4997-bc90-6e074e5293a4)

9) Paste that Connection GUID into the Resolution in your Resolutions file:

```
{
  "type": "CredentialConnection",
  "key": "user",
  "value": "<GUID of your Credential Connection>"
}
```


If a Fabric Upgrade fails because the Upgrader needs one or more Resolutions, the PowerShell script will add entries to the Resolutions file. You will need to open this file and fix the TODOs by filling in the `value` in each new Resolution entry.



