There should be a better way to do this.
Perhaps, someday, there will be.

1) In the browser, open Fabric UX, and navigate to the Data Factory "experience" for your Workspace.
2) You should see this icon in the lower left corner of your browser window:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/38b9fb7e-8547-43ae-ba6a-20a2b4e4780a)

3) Hit F12 to open the developer pane.
4) Click the "Console" tab in the developer pane.
5) Next to the ">" prompt, type `powerBIAccessToken` and hit Enter.
6) Copy the access token: Hover over the string, right-click, and select "Copy string contents."

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/6435fb6c-db81-4d93-a655-9272608d12ff)

Now, you can paste that Access Token anywhere you need it.

Note that this Access Token will expire after an hour or so; when it does so, you'll need to repeat these steps.