# Upgrading a Pipeline? You’ll Need Your Fabric Workspace ID

Before upgrading a pipeline in Microsoft Fabric, make sure you have your **Workspace ID** ready. The steps vary depending on whether you're using **My Workspace** or another workspace.


## Find Your Workspace ID (Not "My Workspace")

If you're working in a Fabric Workspace other than "My Workspace":

1. Open **Fabric UX** in your browser and navigate to the **Data Factory** experience for your workspace.
2. Look for this icon in the lower-left corner of the window:  
   ![Workspace Icon](https://github.com/microsoft/FabricUpgrade/assets/85350198/38b9fb7e-8547-43ae-ba6a-20a2b4e4780a)

3. Your browser URL will include a segment like `/groups/{GUID}/`.
4. That **GUID** is your **Workspace ID**.
---
## Find Your Workspace ID for "My Workspace"

If you're using **My Workspace**, follow these steps:

1. Open **Fabric UX** and go to the **Data Factory** experience.
2. Press **F12** to open the browser’s developer tools.
3. Select the **Network** tab.
4. In the filter field, enter:  
   `metadata/artifacts`  
   *(Make sure the method is GET)*
5. Click on one of your pipelines.
6. Once the pipeline loads, you’ll see a few network entries—mostly GUIDs.
7. Select one of those entries and open the **Response** tab.
8. Look for the property named `folderObjectId`.
9. That’s your **Workspace ID**.  
   ![Developer Tools Response](https://github.com/microsoft/FabricUpgrade/assets/85350198/886b9984-df93-45f6-acd7-c74179599773)
