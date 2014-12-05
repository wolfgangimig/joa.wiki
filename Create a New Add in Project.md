This page describes how to create a new Add-in project.

[Required previous step: Create a New Eclipse Workspace](Create-a-New-Eclipse-Workspace)

## Create new Java Project
* Start Eclipse and choose a [workspace prepared for Add-in development](Configure-Eclipse-Workspace)
* In the main menu, click "File - New - Project..."
* Select "Java Project", "Next >"
* Enter a project name, e.g. "addin1"
* Click "Finish"
* Confirm to open the "Java perspective", check "Remember my decision"

## Configure the JRE for the Java Project
* In "Package Explorer", right-click on the project folder ("addin1").
* Select menu entry "Properties"
* In dialog "Properties for ..." select "Java Build Path" in the left tree
* Select tab "Libraries"
* Select "Java System Library..." and click "Edit..."
* Choose "Workspace default JRE...", "Finish"
* In dialog "Proerties", click button "OK"

## Configure the additional libraries 
* In "Package Explorer", right-click on the project folder ("addin1").
* Select menu entry "Properties"
* In dialog "Properties for ..." select "Java Build Path" in the left tree
* Select tab "Libraries"
* Click button "Add External JARs..."
* Navigate to the [**lib.dir**](Setup-Development-Environment) that contains the JOA libraries and choose "joa-with-dlls.jar" (Hint: there is also a joa-with _out_ -dlls.jar, which is for packaged applications - here the "with-dlls" is requried).
* Expand the entry "joa-with-dlls.jar" in the libraries list and select "Source attachment..."
* Click button "Edit..."
* Select "External Location" and click "External File..." 
* Navigate to the [**lib.dir**](Setup-Development-Environment) that contains the JOA libraries and choose "joa-src.jar".
* In dialog "Properties", click button "OK"

## Add Annotation Processor
The JOA annotation processor looks for classes to be registered with COM or Microsoft Outlook and prepares the registration. It creates the class com.wilutions.com.module.Module which is loaded via reflection. This class contains the classes to be registered. The source code can be found in a directory which is called ".apt_generated" by default.
* In "Package Explorer", right-click on the project folder ("addin1").
* Select menu entry "Properties"
* In the left tree expand "Java Compiler"
* Check "Enable project specific settings"
* Ensure that the "Compiler compliance level is 1.8"
* In the left tree expand "Java Compiler" - "Annotation Processing"
* Check "Enable project specific settings", "Enable annotation processing", "Enable processing in editor"
* In the left tree expand "Java Compiler" - "Annotation Processing" - "Factory Path"
* Check "Enable project specific settings"
* Click "Add External JARs..."
* Navigate to the [**lib.dir**](Setup-Development-Environment) that contains the JOA libraries and choose "joa-processor.jar".
* In dialog "Properties", click button "OK"
* Confirm to rebuild the project


