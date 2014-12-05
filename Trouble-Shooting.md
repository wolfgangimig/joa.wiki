## New Addin is not loaded

* GUID might be in wrong format: missing curly braces or hyphens.
* to be continued

## Addin Keeps Deactivated

* Start Windows registry editor
* Select key `HKEY_CURRENT_USER\Software\Microsoft\Office\15.0\Outlook\Resiliency`
* Delete all values under this key.
* see also: [Fix Inactive Outlook Addin](http://www.outlook-apps.com/inactive-outlook-add-ins/)