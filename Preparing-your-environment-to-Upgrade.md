# Prepare your environment
## Make sure that you have the right PowerShell installed.
You need to have installed on your machine PowerShell 7.4.2 (or higher) for x64.

If you do not have this installed, go here: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4 and follow the instructions you find there. I found this section: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4#installing-the-msi-package to be the most straightforward. Make sure that you select the x64 version.

## Install and import the FabricPipelineUpgrade module.
Open a PowerShell 7 (x64) shell: Click the "Search" and start typing "PowerShell 7" until you see:

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/8744d3fb-40d6-4e2c-88ac-563ab32ea4c9)

and click on that. You may want to right-click and select "Run as administrator."

In your PowerShell, type

`Install-Module Microsoft.FabricPipelineUpgrade -Repository PSGallery -SkipPublisherCheck`

When that finishes, type

`Import-Module Microsoft.FabricPipelineUpgrade`

If this complains about signing or such, type:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

(You may need to be an administrator to do this).

And try again.

## Check your installation
In PowerShell, type

`Get-Command -Module Microsoft.FabricPipelineUpgrade`

and you should see:

![command output](https://github.com/user-attachments/assets/640b7c9a-db8f-4938-bcae-a2689f2f4b9d)

