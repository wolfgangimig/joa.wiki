As a proof of concept, the C# code introduced in the MSDN example [How to Display Custom Task Panes with E-Mail Messages in Outlook](http://msdn.microsoft.com/en-us/library/bb608622(v=vs.90).aspx) was transformed to JOA and can be found in the example [CreateNoteAddin](https://github.com/wolfgangimig/joa/tree/master/java/examples/CreateNoteAddin).


![Screenshot](https://github.com/wolfgangimig/joa/blob/master/Screenshot1.png)


To start and debug the example, create the launch conditions as described in [Create a new Debug Configuration](https://github.com/wolfgangimig/joa/wiki/Create-a-New-Debug-Configuration). Choose "Outlook14RibbonXAddinJ" as project.

### Comments on this Example
* This example shows a JavaFX scene in a custom task pane, see `NoteTaskPane.createScene()`. 
* A user defined icon is displayed in a ribbon button.
* An ANT script, `deploy.xml`, is provided to build an MSI installer for a packaged JavaFX application - see [How To: Create a Windows Installer MSI File](https://github.com/wolfgangimig/joa/wiki/How-To:-Create-a-Windows-Installer-MSI-File). 

