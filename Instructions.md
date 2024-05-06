# How to upgrade an ADF Pipeline.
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
2) Open a Windows PowerShell terminal **AS ADMIN**.
   a) Ensure that the PowerShell version is at least 7.
   b) If you do not have Windows PowerShell 7 (x64), you will need to download and install it.
3) In order to run the PowerShell script later, you will need to `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.
4) Open a text document. You don't need to name it or save it; just open it.
5) Copy the contents of "FabUp.txt" into that new text document.
6) Replace the `cluster`, `workspace`, and `resolutionsFilename` options with your own.
7) In Fabric UX, open the developer pane (e.g., F12).
8) Click the "Console" tab in the developer pane.
9) Next to the ">" prompt, type `powerBIAccessToken` and hit enter.
10) Copy the access token. It's okay to copy the open and close single quotes.
11) Return to your text document and replace `fabricToken` option value with the access token you just copied.
12) Now, copy the entire contents of your text document.
13) Return to your PowerShell terminal and paste the command line there.
14) The PowerShell script will pop up a File Explorer that allows you to select the file you would like to upgrade.
15) Select the file you recently downloaded from ADF (`<your pipeline name>_support_live.zip`).
16) Ta da.

## The Resolutions file
The FabricUpgrader cannot (currently) upgrade an ADF LinkedService to a Fabric Connection.
Therefore, you will need to help by making the Fabric Connection(s) yourself and telling the FabricUpgrader which Fabric Connection correlates to which ADF LinkedService.


