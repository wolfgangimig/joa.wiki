This page lists the steps to configure an Eclipse workspace for developing Add-ins with JOA.

[Required previous step: Setup Development Environment](Setup-Development-Environment)

## Configure Eclipse
* Start Eclipse and choose a new workspace directory
* Click the button with the arrow icon at the top right corner of the welcome page (hint text "Workbench")
* Click in the main menu: Window - Preferences
* In dialog "Preferences", expand in the left tree: Java - Installed JREs 

### Add 64bit JRE
* Click button "Add..." again and select "Standard VM".
* In dialog "JRE Definition", click "Directoy..." and select the installation directory of the 64bit JDK, e.g. "D:\Program Files\Java\jdk1.8.0_20".
* Change the JRE name field to "jdk8_64".
* Click "Finish"

### Add 32bit JRE
If you plan to develop for 32bit Windows:
* Click button "Add...", select "Standard VM"
* In dialog "JRE Definition", click "Directoy..." and select the installation directory of the 32bit JDK, e.g. "D:\Program Files (x86)\Java\jdk1.8.0_20".
* Change the JRE name field to "jdk8_32".
* Click "Finish"

### Set Default JRE
* In dialog "Preferences", set the default JDK to "jdk8_64".

_Hint: Because a JOA Add-in and Outlook run in different processes, the Add-in can be executed in a 64bit Java runtime while Outlook runs as 32bit application. The reverse constellation, Add-in is 32bit and Outlook is 64bit, is basically possible too. But there is a limitation when registering the native components of the JOA Add-in with Windows: as a 32bit Add-in, it cannot register the native components with the 64bit Windows registry branch. Thus, to keep it easy: Choose 64bit JDK for 64bit Windows target computers (Outlook might be 32bit or 64bit). Choose 32bit JDK for 32bit Windows target computers (Outlook is 32bit of course)._
