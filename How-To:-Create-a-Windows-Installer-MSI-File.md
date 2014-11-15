This page describes how to create a Windows Installer file for a self-contained Java application (includes a JVM). 

The JDK provides special ANT tasks to generate deployment files. They depend on the "Windows Installer XML (WiX) toolset" which is a free toolset available at [wixtoolset.org](http://wixtoolset.org/).

A template ANT script for this task can be found at: [lib/deploy](https://github.com/wolfgangimig/joa/tree/master/java/lib/deploy).

### Example
This example uses the Add-in described in the [tutorial](Tutorial).

* 