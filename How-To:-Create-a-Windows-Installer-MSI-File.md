_This steps are based on a manual of ORACLE for [Deploying JavaFX Applications](https://docs.oracle.com/javafx/2/deployment/self-contained-packaging.htm). Unfortunately, some JDK 8 versions do not produce reliably results. It is recommended to use an installer tool that copies your application and the entire JRE into the target directory._


This page describes how to create a Windows Installer file for a self-contained Java application (includes a JVM). 

The JDK provides special ANT tasks to generate deployment files. They depend on the "Windows Installer XML (WiX) toolset" which is a free toolset available at [wixtoolset.org](http://wixtoolset.org/).

A template ANT script "deploy.xml" for this task can be found at: [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy). Some properties in this script have to be adopted, e.g. the application name. Then, a first run has to be performed, to let the WiX toolset create an additional configuration file (.wxs file). It has to be extended by custom actions for registering and un-registering the Add-in. This procedure has to be accomplished once for 32bit and 64bit separately. 


## Example
This example uses the Add-in described in the [tutorial](Tutorial).

### 1. Define a class derived from AddinApplication
The JavaFX packager tasks require to have the main class defined in the project's jar file.

* Define class `TutorialApplication` derived from `AddinApplication`:

TutorialApplication.java:

    package addin1;

    import com.wilutions.joa.AddinApplication;

    public class TutorialApplication extends AddinApplication {
        public static void main(String[] args) {
            AddinApplication.main(args);
        }
    }


### 2. Create a deploy.xml script based on the template

* Copy the directory [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy) and all included files into the project directory "TutorialAddin1".
* Edit the file TutorialAddin1/deploy/deploy.xml and modify the following properties. The comment above each property gives some more information about it.

deploy.xml:

        ...
        <property name="application.name" value="JOA Tutorial Addin" />
        <property name="application.version" value="1.1" />
        <property name="application.vendor" value="WILUTIONS" />
        ...
        <property name="javafx.main.class" value="addin1.TutorialApplication" />
        ...
        <property name="application.classpath" value="joa_without_dlls.jar" />
        ...
        <property name="install.all-users" value="false" />
        ...
        <property name="lib.dir" value="${project.dir}/../../lib" />


If the Addin application JAR is build from classes of several projects, add the classes directory of this projects at:

        <!-- Define which class files to include -->
        <fileset dir="${project.dir}/bin" />
        <!-- other projects: fileset dir="${project.dir}/../other-project/bin" / -->


Additional required JAR files that were listed in the `application.classpath` property have to be added at:

	<!--
	    Add dependencies from ${application.classpath} 
	-->
        <fx:fileset dir="other-lib-dir" includes="*.jar" />



* Save the changes

### 3. Perform a first run to obtain a .wxs file

* In the Package Explorer, right-click on deploy.xml, select "Run As - ANT build ..." 
* In dialog "Edit Configuration" select tab "JRE"
* Click "Separate JRE" and select "jdk8_32"
* Click "Run"


The build process starts and finishes with the following line which mentions a particular directory name.

    Config files are saved to C:\Users\...\AppData\Local\Temp\fxbundler...\windows. Use them to customize package.

_Hint: Ignore line "The jar joa.jar has a main class ... that does not match the declared ..." and other warnings_

* Navigate to the directory and copy the files "JOA Tutorial Addin.wxs" and "JOA Tutorial Addin.ico" to "TutorialAddin1/deploy/32/package/windows".
* Refresh the Package Explorer view: right-click "TutorialAddin1", select "Refresh".

### 4. Insert the custom actions into the .wxs file

* Open the file "TutorialAddin1/deploy/32/package/windows/JOA Tutorial Addin.wxs". E.g. right-click file in Package Explorer, select "Open With - Text Editor".
* Insert the following lines between the comments with "`...Lines to insert...`" into the .wxs file. This lines define the custom actions to be executed to register or un-register the Add-in.

JOA Tutorial Addin.wxs:

    <?xml version="1.0" encoding="utf-8"?>
    <Wix xmlns="http://schemas.microsoft.com/wix/2006/wi"
         xmlns:util="http://schemas.microsoft.com/wix/UtilExtension">
        <Product Id="6fe5424f-b19d-4214-800a-038f0e6f911d" Name="JOA Tutorial Addin" 

            ...
            <UI/>
            <Icon Id="DesktopIcon.exe" SourceFile="JOA Tutorial Addin.ico" />
            <Icon Id="StartMenuIcon.exe" SourceFile="JOA Tutorial Addin.ico" />

            <!-- Lines to insert start here ... -->

            <CustomAction Id='RegisterServer' FileKey='LauncherId' ExeCommand='/RegisterServer user' Return='ignore' />
            <CustomAction Id='UnregisterServer' FileKey='LauncherId' ExeCommand='/UnregisterServer user' Return='ignore' />

            <InstallExecuteSequence>
                <Custom Action='RegisterServer' After='InstallFinalize'>NOT Installed</Custom>
                <Custom Action='UnregisterServer' After='InstallInitialize'>(NOT UPGRADINGPRODUCTCODE) AND (REMOVE="ALL")</Custom>
            </InstallExecuteSequence>

            <!-- ... Lines to insert end here -->

        </Product>
    </Wix>

### 5. Execute the ANT script to generate the final MSI

* Execute the ANT script "deploy.xml" again. 
* The generated MSI package is stored in "TutorialAddin1/dist/32/bundles".

### 6. Repeat the steps for a 64bit installer
The steps 2. to 4. have to be repeated for a 64bit installer. In step 2., select the 64bit JDK to run the ANT script. The .wxs file will be generated at location "TutorialAddin1/deploy/32/package/windows/JOA Tutorial Addin.wxs".

### 6. Update the MSI installers after code changes
As long as the properties in "deploy.xml" do not change, only step 5. has to be executed (for each architecture - 32bit/64bit). If e.g. the version number in "deploy.xml" has to be incremented, the steps 2. to 5. have to be repeated.

### 7. Installation Requirements
The packaged application depends on Visual Studio 2010 Runtime Components which are not installed by the MSI ([might be fixed in JDK 8u40](https://github.com/zonski/javafx-maven-plugin/issues/74)).

[Visual Studio 2010 Runtime Components 64bit](http://www.microsoft.com/de-de/download/details.aspx?id=13523)

 
### 8. Show STDOUT messages
In order to see messages printed on stdout, start the application in the target directory with command line option "/Debug". 

### 9. FAQ
* Error "no main class" during installation is usually caused by an incomplete classpath. Check property `application.classpath`, list of source dirs at `<!-- Define what files to include -->` and list of depencencies at `Add dependencies from ${application.classpath}`.
* Error "...failed to create task or type javafx:com.sun.javafx.tools.ant:application..." is flagged when using a JRE instead of a JDK.
