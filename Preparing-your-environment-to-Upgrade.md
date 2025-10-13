
# Prepare Your Environment for Fabric Pipeline Upgrade

Before you start upgrading pipelines, verify your environment has the required tools and modules:

## Install PowerShell 7.4.2 (x64) or Later

You’ll need **PowerShell 7.4.2 or higher installed on your machine. 

[Download PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4)

---

## Install and Import the `FabricPipelineUpgrade` Module

1. Open PowerShell 7 (x64).

Select the Start menu, search for **PowerShell 7**, open the app's context menu, and select **Run as administrator**.

![image](https://github.com/microsoft/FabricUpgrade/assets/85350198/8744d3fb-40d6-4e2c-88ac-563ab32ea4c9)

 Right-click and choose **Run as administrator** for elevated permissions.

2. In the elevated PowerShell window, install the module from the PowerShell Gallery:

```
Install-Module Microsoft.FabricPipelineUpgrade -Repository PSGallery -SkipPublisherCheck
```
3. Import the module into your session:
```
Import-Module Microsoft.FabricPipelineUpgrade
```
If you see a signing or execution policy error, run this command and then import the module again:
```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
## Verify Your Installation
Run this command to confirm the module loaded correctly:
```
Get-Command -Module Microsoft.FabricPipelineUpgrade
```
You should see output similar to this. Version number would be based on the latest published version:
<img width="1099" height="216" alt="VerifyPSInstallation" src="https://github.com/user-attachments/assets/808de11f-9c3e-46bb-974b-675d73cbe1af" />

