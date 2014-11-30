This page lists the steps to configure an Eclipse workspace for developing Add-ins with JOA.

[Required previous step: Setup Development Environment](Setup-Development-Environment)

## Configure Eclipse
* Start Eclipse and choose a new workspace directory
* Click the button with the arrow icon at the top right corner of the welcome page (hint text "Workbench")
* Click in the main menu: Window - Preferences
* In dialog "Preferences", expand in the left tree: Java - Installed JREs 

### Add 32bit JRE
If you plan to develop for 32bit Windows:
* Click button "Add...", select "Standard VM"
* In dialog "JRE Definition", click "Directoy..." and select the installation directory of the 32bit JDK, e.g. "D:\Program Files (x86)\Java\jdk1.8.0_20".
* Change the JRE name field to "jdk8_32".
* Click "Finish"

### Add 64bit JRE
If you develop on 64bit Windows:
* Click button "Add..." again and select "Standard VM".
* In dialog "JRE Definition", click "Directoy..." and select the installation directory of the 64bit JDK, e.g. "D:\Program Files\Java\jdk1.8.0_20".
* Change the JRE name field to "jdk8_64".
* Click "Finish"

### Set Default JRE
* In dialog "Preferences", set the default JDK as follows: Click the check box left to "jdk8_32", if your Outlook is 32bit. Click the check box left to "jdk8_64", if your Outlook is 64bit.
* Click "OK"

_Hint: Although your JOA Add-in and Outlook run in different processes, they should always run with the same processor architecture model (32/64 bit). This is because the joa.dll is usually extracted from the joa-with-dlls.jar file, but only for the same architecture as the JRE is executed. Outlook loads the joa.dll to provide a frame window for task panes and form regions._
