Sure, you _could_ just [add Upgraders](https://github.com/microsoft/FabricUpgrade/wiki/How-To:-Add-an-Upgrader), but maybe you want to do something more glorious.

Here's a TODO list of things that would be pretty nice to have.

We need an official ADO build pipeline.

We need an official ADO pipeline to sign and publish the FabricUpgrade PowerShell Module.

Currently, the code does not reuse its HttpClient nor HttpClientHandler. Best practices says we should.

The current method of acquiring a Fabric Access Token is terrible. We probably should NOT add that to this module. We should make a separate Microsoft.FabricManagement PowerShell module that provides functionality, like the MicrosoftPowerBIMgmt PowerShell module does.

The code that parses a LogicApps Workflow Expression is ad-hoc. It would be great to build a "real" parser here that was closer to the one used in LogicApps itself.

In the PropertyCopier, we don't yet handle validating Array elements, and we probably should.

Parameter Assignments don't handle Object Parameters.

The WebActivity requires its HostNameToConnectionId Resolution to map only the HostName of the URL in the ADF Activity. It might prove useful to be able to map the HostName and some of the relative URL. For example, "https://contoso.com/admin" => connectionId.

Convert the expression `pipeline().Pipeline` to `pipeline().PipelineName`.

