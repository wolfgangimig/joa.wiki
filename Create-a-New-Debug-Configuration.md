A JOA Add-in can be easily debugged as stand-alone Java application, since it runs in a separate process. In order to run and debug, register and unregister the Add-in, three debug configurations are created in the following.

[Required previous step: Create Add-in Class](Create-a-New-Add-in-Class)

## Create Configuration to Debug/Run
* In the main menu click "Run" - "Debug Configurations..."
* In dialog "Debug Configurations" select "Java Application" in the left list
* Press the New button (hint text: "New launch configuration") above the left list
* Enter a name, e.g. "JoaAddin1"
* Select a project, e.g. "TutorialAddin1"
* Enter as "Main class": `com.wilutions.joa.AddinApplication`
* Optional: select tab "Arguments", enter "-ea" as "VM arguments" to enable assertions
* Click button "Apply"

## Create Configuration to Register
* Select the new debug configuration from the previous step in the left list
* Click the Copy button (hint text: "Duplicates the ...") above the left list
* Modify the configuration name, e.g. "JoaAddin1 Register"
* Select tab "Arguments", enter `/RegisterServer user`
* Click button "Apply"

## Create Configuration to Unregister
* Select the new debug configuration from the previous step in the left list
* Click the Copy button (hint text: "Duplicates the ...") above the left list
* Modify the configuration name, e.g. "JoaAddin1 Unregister"
* Select tab "Arguments", enter `/UnregisterServer user`
* Click button "Apply"

## Finished
* Click button "Close"

## Check Debug/Run Configuration
* In the main menu select "Run" - "Debug Configurations..." 
* Select the previously created configuration to register the Add-in, e.g. "JoaAddin1 Register"
* Click "Debug"

The console window should display an output like this:

    javaHome=D:\Program Files\Java\jdk1.8.0_25\jre
    isSelfContainedApp=false
    Register for user at path="D:\Program Files\Java\jdk1.8.0_25\jre\bin\javaw.exe" -classpath "D:\java\workspace_joa\CustomAppointment\bin;D:\git\joa\java\lib;D:\git\joa\java\lib\joa.jar" com.wilutions.joa.AddinApplication
    joa.dll loaded from C:\Users\Wolfgang\AppData\Local\Temp\joa_0_4_0\joa64.dll
    register custapp.AppointmentAddin /user
    registerAddin app=Outlook, progId=AppointmentAddin.Class
    C:\Windows\SysWOW64\regsvr32 /s /n  /i:"user AppointmentAddin.Class" "C:\Users\Wolfgang\AppData\Local\Temp\joa_0_4_0\joa32.dll"
    C:\Windows\System32\regsvr32 /s /n  /i:"user AppointmentAddin.Class" "C:\Users\Wolfgang\AppData\Local\Temp\joa_0_4_0\joa64.dll"
    registerAddin app=Outlook, progId=JoaUtilAddin.Class


_Hint: If you receive the exception "java.lang.ClassNotFoundException: com.wilutions.com.module.Module", repeat carefully the steps that set up the [annotation processor](Create-a-New-Add-in-Project#add-annotation-processor). If everything seems to be OK, clean and re-build the project_

https://github.com/wolfgangimig/joa/wiki/Create-a-New-Add-in-Project#add-annotation-processor

* Check the other debug configurations. When starting the configuration to "Debug/Run" (without arguments), the program keeps running until it is stopped in the debugger. The debugger window can be opened via "Window" - "Show View" - "Other..." - "Debug" - "Debug". In order to kill the program, right-click on the program name entry and click "Terminate and Remove".
* After executing a debug configuration, the configuration gets available in the drop down menu next to the button with the green "bug" icon.