This page describes how to setup the development environment.

## Download and install Eclipse IDE for Java Developers
* Eclipse requires a Java runtime, it can be found [here](https://www.java.com/de/download/).
* Eclipse IDE for Java Developers can be downloaded [here](https://www.eclipse.org/downloads/).
* Unpack Eclipse e.g. into C:\Program Files\eclipse

## Assign a Java runtime to Eclipse
Eclipse tends to lose the location of the Java runtime, if another Java version is installed later. For this reason, one should follow the recommendation of the Eclipse team and specify the Java runtime to be used in the eclipse.ini file. Unfortunately this file does not have valid line breaks (in Windows). So it cannot be edited with notepad. 
* Start "WordPad" from Windows Accessories and open the file "eclipse.ini" from the installation directory, e.g. "C:\Program Files\eclipse\eclipse.ini".
* "Specifying the JVM" as described [here](https://wiki.eclipse.org/Eclipse.ini), the lines "-vm 'newline' C:\Program Files\Java\jre8\bin\javaw.exe" are needed.

Example (the path to javaw.exe must fit the Java runtime installation):

    -vm
    c:\Program Files\Java\jre1.8.0_25\bin\javaw.exe
    -vmargs
    -Dosgi.requiredJavaVersion=1.6
    -Xms40m
    -Xmx512m


## Install JDKs
Download and install JDK 8 for Windows from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 

The 64bit JDK is requried to develop Add-ins for 64bit Windows (Outlook might be 32 or 64bit). The 32bit JDK is requried to create MSI installer packages for 32bit Windows.


## Download JOA
* Download JOA as ZIP package or clone the GIT repository. Have a look at [Home](Home) to find out which is the current version.
* Provide the "/java/lib" folder found in JOA in an arbitrary directory. It is called **lib.dir** in the wiki pages.
