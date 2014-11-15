This page describes how to create a Windows Installer file for a self-contained Java application (includes a JVM). 

The JDK provides special ANT tasks to generate deployment files. They depend on the "Windows Installer XML (WiX) toolset" which is a free toolset available at [wixtoolset.org](http://wixtoolset.org/).

A template ANT script for this task can be found at: [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy).

### Example
This example uses the Add-in described in the [tutorial](Tutorial).

* Copy the directory [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy) and all included files into the project directory "TutorialAddin1".
* Edit the file TutorialAddin1/deploy/deploy.xml and modify the following properties:

deploy.xml:

	<property name="application.name" value="Your Application Name" />
	<property name="application.version" value="1.0" />
	<property name="application.vendor" value="Your Vendor Name" />


* Save the changes
* Right-click on deploy.xml, select "Run As - ANT build ..." 
* In dialog "Edit Configuration" select tab "JRE"
* Click "Separate JRE" and select "jdk8_32" (resp. "jdk8_64" to create 64bit installer file)
* Click "Run"


The build process starts and finishes with this line:

    Config files are saved to C:\Users\...\AppData\Local\Temp\fxbundler...\windows. Use them to customize package.



