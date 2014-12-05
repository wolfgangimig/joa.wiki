This page describes how to add a new Add-in class to an Add-in project.

[Required previous step: Create a New Add in Project](Create-a-New-Add-in-Project)

## Create New Add-in Class
* In "Project Explorer", right-click on project folder
* Select "New" - "Class"
* Enter a "Package", e.g. "addin1"
* Enter a "Name", e.g. "JoaAddin1"
* Right to "Superclass" click "Browse..."
* Type "OutlookAddin" and select the entry "OutlookAddin..." in the list box below, click "OK.
* Click "Finish"

## Add Class Annotations
The Windows COM technology needs to be able to find the Add-in class in the Windows registry. Therefore a program ID and a GUID has to be assinged to the Add-in class. Furthermore, the Add-in has to be registered with Outlook.

* Insert the following `@CoClass` and `@DeclAddin` annotations before the Add-in class definition to prepare the next inputs

JoaAddin1.java:

    @CoClass(progId = "PROGID", guid = "GUID")
    @DeclAddin(friendlyName = "FNAME", description = "DESCRIPTION", application = OfficeApplication.Outlook, loadBehavior = LoadBehavior.LoadOnStart)
    public class JoaAddin1 extends OutlookAddin {
        ...

* Choose a program ID, e.g. the class name plus ".Class", and substitute it for the placeholder `PROGID`.
* Create a GUID e.g. with [gitgen](http://www.guidgen.com/) and substitute it for the placeholder `GUID`.
* Choose a friendly name for the Add-in and replace `FNAME`. This name is displayed in the Outlook configuration and when the Add-in is loaded.
* Choose a description for the Add-in and replace 'DESCRIPTION'. The description is displayed in the Outlook configuration.
* The annotation definition should look like this now: 

JoaAddin1.java:

    @CoClass(progId = "JoaAddin1.Class", guid = "{d5f0439b-27ea-4848-a230-3fa5496ea5e1}")
    @DeclAddin(friendlyName = "My First JOA Add-in", description = "Example for an Outlook Add-in developed in Java", application = OfficeApplication.Outlook, loadBehavior = LoadBehavior.LoadOnStart)
    public class JoaAddin1 extends OutlookAddin {
        ...

* Make sure the GUID is enclosed in curly braces and has hyphens at the correct places.
* Press CTRL-SHIFT-O and Eclipse finds the required import statements.

## Add an Add-in Declaration
Add-ins require to be registered with Microsoft Outlook. The JOA annotation processor looks for classes annotated with `@DeclAddin` and prepares the registration.
* Choose a "friendly name" for the Add-in. This name is displayed in the Outlook configuration and when the Add-in is loaded.
* Choose a "description" for the Add-in. The description is displayed in the Outlook configuration.
* Select the load behavior, which defines, whether the Add-in is loaded on start or when the user tries to interact with it the first time.
* Example:

`@DeclAddin(application = OfficeApplication.Outlook, loadBehavior = LoadBehavior.LoadOnStart, friendlyName = "My First JOA Add-in", description = "Example for an Outlook Add-in developed in Java")`

* Press CTRL-SHIFT-O and Eclipse adds the required import statements.

## Code Summary
The class definition should look like this now:

    package addin1;
    
    import com.wilutions.com.CoClass;
    import com.wilutions.joa.DeclAddin;
    import com.wilutions.joa.LoadBehavior;
    import com.wilutions.joa.OfficeApplication;
    import com.wilutions.joa.outlook.OutlookAddin;
    
    @CoClass(progId = "JoaAddin1.Class", guid = "{d5f0439b-27ea-4848-a230-3fa5496ea5e1}")
    @DeclAddin(application = OfficeApplication.Outlook, loadBehavior = LoadBehavior.LoadOnStart, friendlyName = "First JOA Add-in", description = "Example for an Outlook Add-in developed in Java")
    public class JoaAddin1 extends OutlookAddin {
    
    }

