## New Addin is not loaded

* GUID might be in wrong format: missing curly braces or hyphens.
* Classpath is too long: When the addin is registered, the command line to start the addin is inserted into the registry under `HKEY_CURRENT_USER\Software\Classes\Wow6432Node\CLSID\<guid>\LocalServer32`. This value can have only 16383 characters. The addin is not loaded by Outlook, if the classpath is longer.

## Addin Keeps Deactivated

* Start Windows registry editor
* Select key `HKEY_CURRENT_USER\Software\Microsoft\Office\15.0\Outlook\Resiliency`
* Delete all values under this key.
* see also: [Fix Inactive Outlook Addin](http://www.outlook-apps.com/inactive-outlook-add-ins/)