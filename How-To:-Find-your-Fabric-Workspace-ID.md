You will need your Fabric Workspace ID in order to Upgrade a Pipeline.

If you have selected the "My Workspace" workspace, then you will need to work pretty hard to get your workspace ID.

See a little further down for the fun.

# Find your workspace ID - Not "My Workspace"
1) In the browser, open Fabric UX, and navigate to the Data Factory "experience" for your Workspace.
2) You should see this icon in the lower left corner of your browser window:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/38b9fb7e-8547-43ae-ba6a-20a2b4e4780a)

3) If you have made or are using a Fabric Workspace that is _not_ "My Workspace", then the URL will include `.../groups/{GUID}/...`.
4) That GUID is your workspace ID.

# Find your workspace ID for "My Workspace"
If you are using "My Workspace," then there are a few ways you can find your Workspace ID.

I will describe one; there are lots of other, even more unwieldy, ways to do this.

1) In the browser, open Fabric UX, and navigate to the Data Factory "experience." You should see this icon in the lower left corner of your browser window:
![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/38b9fb7e-8547-43ae-ba6a-20a2b4e4780a)
2) Press F12 to open the developer pane in the browser.
3) Select the "Network" tab.
4) In the Filter field, enter `metadata/artifacts -visit method:GET`.
5) Click on one of your Pipelines in the Workspace.
6) When the Pipeline opens, you should see only a few entries in the traffic. They will appear to be just GUIDs.
7) Select one of those items, and select the Response tab.
8) In the Response pane, you will see a property named "folderObjectId".
9) That's your Workspace ID.

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/886b9984-df93-45f6-acd7-c74179599773)

If there's a better way to do this, let me know!