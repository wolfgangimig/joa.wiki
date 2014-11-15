This page describes how to create a Windows Installer file for a self-contained Java application (includes a JVM). 

The JDK provides special ANT tasks to generate deployment files. They depend on the "Windows Installer XML (WiX) toolset" which is a free toolset available at [wixtoolset.org](http://wixtoolset.org/).

A template ANT script for this task can be found at: [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy).

### Example
This example uses the Add-in described in the [tutorial](Tutorial).

* Copy the directory [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy) and all included files into the project directory "TutorialAddin1".
* Edit the file TutorialAddin1/deploy/deploy.xml and modify the following properties:

deploy.xml:

	<property name="application.name" value="JOA Tutorial Addin" />
	<property name="application.version" value="1.1" />
	<property name="application.vendor" value="WILUTIONS" />


* Save the changes
* In the Package Explorer, right-click on deploy.xml, select "Run As - ANT build ..." 
* In dialog "Edit Configuration" select tab "JRE"
* Click "Separate JRE" and select "jdk8_32" (resp. "jdk8_64" to create 64bit installer file)
* Click "Run"


The build process starts and finishes with the following line which mentions a particular directory name.

    Config files are saved to C:\Users\...\AppData\Local\Temp\fxbundler...\windows. Use them to customize package.


* Navigate to the directory and copy the files "JOA Tutorial Addin.wxs" and "JOA Tutorial Addin.ico" to "TutorialAddin1/deploy/32/package/windows" (resp. .../64/... for 64bit installer file).



