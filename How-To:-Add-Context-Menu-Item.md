This page explains how to add a context menu item. Outlook provides several context menus. It depends on the selected UI element, which context menu is displayed. For a complete list of all available context menus, see [Extending the User Interface in Outlook 2010](https://msdn.microsoft.com/en-us/library/office/ee692172(v=office.14).aspx).

Context menu extensions are defined along with ribbon bars in the XML text returned by GetCustomUI. The following example extends the context menu of a mail item (in the explorer list) by a separator and a button with caption "My button".

	<?xml version="1.0" encoding="utf-8"?>
	<customUI xmlns="http://schemas.microsoft.com/office/2009/07/customui"
		onLoad="onLoadRibbon">
		<ribbon>
			...
		</ribbon>
	
		<contextMenus>
			<contextMenu idMso="ContextMenuMailItem">
				<menuSeparator id="MySeparator" />
				<button id="MyButton" label="My button" onAction="onMyButtonClick" />
			</contextMenu>
		</contextMenus>
	</customUI>


The button click handler has to be defined in the add-in class as follows:

	public void onMenuButtonClicked(IRibbonControl control) {
	}


In order to display a custom image in the item, define a callback function in the XML attribute "getImage" that returns the image. The function has to be implemented in the Add-in class similar to the click handler. The button label, visible state, etc. can also be requested by callback functions. The following example shows how to achieve this:


Custom UI XML:


		<contextMenus>
			<contextMenu idMso="ContextMenuMailItem">
				<menuSeparator id="MySeparator" />
				<button id="MyButton"
					getLabel="getMenuButtonLabel"
					getImage="getMenuButtonImage"
					getVisible="getMenuButtonVisible"
					onAction="onMenuButtonClicked"
				/>
			</contextMenu>
		</contextMenus>


Add-in class:

	public void onMenuButtonClicked(IRibbonControl control) {
		Object owner = getApplication().ActiveExplorer();
		String controlId = control.getId();
		MessageBox.show(owner, "hello", "Button " + controlId + " clicked", null);
	}
	
	public Dispatch getMenuButtonImage(IRibbonControl control) {
		return ribbonIcons.get("MyHappyFaceIcon.png");
	}
	
	public String getMenuButtonLabel(IRibbonControl control) {
		return "My Button Label " + (new Date(System.currentTimeMillis()));
	}
	
	public Boolean getMenuButtonVisible(IRibbonControl control) {
		return true;
	}


_Hint: Make sure you have an XML namespace definition newer than "...2006...": xmlns="http://schemas.microsoft.com/office/2009/07/customui". Otherwise context menu tags will cause Outlook to ignore the entire custom UI definition - your ribbon bar will not be displayed._