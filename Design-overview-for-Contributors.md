This document is intended to provide a high-level design overview for Contributors.
The real design document is, of course, the code itself; this document will help you get started.

# The General Structure

## The ExposedCommands
The `ExposedCommands.cs` file includes the PowerShell cmdlets that are exposed by the FabricUpgrade PowerShell Module.

The `ToPublish/Microsoft.FabricUpgrade.psd1` file has the same list of exposed commands.

These cmdlets are absolutely standard cmdlets; there's nothing special here.

The [Tutorial](https://github.com/microsoft/FabricUpgrade/wiki/The-FabricUpgrade-Tutorial) and [Instructions](https://github.com/microsoft/FabricUpgrade/wiki/Instructions) show how these cmdlets work.

