This page explains how to add a context menu item. Outlook provides several context menus. It depends on the selected UI element, which context menu is displayed. For a complete list of all available context menus, see [Extending the User Interface in Outlook 2010](https://msdn.microsoft.com/en-us/library/office/ee692172(v=office.14).aspx).

Context menu extensions are defined along with the ribbon bars in the XML text returned by GetCustomUI. The following example extends the context menu of a mail item (in the explorer list) by a separator and a button with caption "Clickme".

	<?xml version="1.0" encoding="utf-8"?>
	<customUI xmlns="http://schemas.microsoft.com/office/2009/07/customui"
		onLoad="onLoadRibbon">
		<ribbon>
			...
		</ribbon>
	
		<contextMenus>
			<contextMenu idMso="ContextMenuMailItem">
				<menuSeparator id="MySeparator" />
				<button id="MyButton" label="Clickme" />
			</contextMenu>
		</contextMenus>
	</customUI>





