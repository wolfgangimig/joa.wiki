As a proof of concept, the C# code used in the MSDN article [Extending the User Interface in Outlook 2010](http://msdn.microsoft.com/en-us/library/ee692172(office.14).aspx) has been transformed to JOA and can be found in the example [Outlook14RibbonXAddinJ](https://github.com/wolfgangimig/joa/tree/master/java/examples/Outlook14RibbonXAddinJ).

To start and debug the example, create the launch conditions as described in [Create a new Debug Configuration](https://github.com/wolfgangimig/joa/wiki/Create-a-New-Debug-Configuration). Choose "Outlook14RibbonXAddinJ" as project.

### Comments on the Example
* The C# code cannot be compiled with Visual Studio 2012. Until now, no solution was found for this compile error:
    MSB4018: The "FindRibbons" task failed unexpectedly.

* Reading the property AttachmentSelection always results in an error inside Outlook. This applies for a VBS script and a VBA macro too, see /vbscript/ExplorerAttachmentSelectionFails.vbs. Because of point 1, it could not be tested whether the property can be accessed in a C# Add-in.

* JOA cannot distribute the interfaces to be implemented by an Add-in over several classes. This is why `RibbonXAddin` is derived from `ThisAddin`. 

