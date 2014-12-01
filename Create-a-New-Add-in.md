## Prerequisites

[Setup Development Environment](https://github.com/wolfgangimig/joa/wiki/Setup-Development-Environment): Install IDE, Java SDK, etc.

[Create a Workspace](https://github.com/wolfgangimig/joa/wiki/Create-a-New-Eclipse-Workspace) or choose an existing.

## Create a New Project
[Create a Project](https://github.com/wolfgangimig/joa/wiki/Create-a-New-Add-in-Project)

## Create an Add-in Class
[Create an Add-in Class](https://github.com/wolfgangimig/joa/wiki/Create-a-New-Add-in-Class)

## Create Launch Configurations
* [Create a New Debug Configuration](Create-a-New-Debug-Configuration)

## Create Globals Class
Create the class `Globals` with static methods to easily access the Add-in object from everywhere.

    public class Globals {

        private static JoaAddin1 addin;
	
        protected static void setThisAddin(JoaAddin1 addin) {
             Globals.addin = addin;
        }
	
        public static JoaAddin1 getThisAddin() {
             return addin;
        }
    }
    
Add a constructor to the Add-in class which sets the global reference to the Add-in:

	public JoaAddin1() {
		Globals.setThisAddin(this);
	}
