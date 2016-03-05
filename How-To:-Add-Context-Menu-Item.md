This page explains how to add a context menu item. Outlook provides several context menus. It depends on the selected UI element, which context menu is displayed. For a complete list of all available context menus, see [Extending the User Interface in Outlook 2010](https://msdn.microsoft.com/en-us/library/office/ee692172(v=office.14).aspx).

As a ribbon bar definition, context menu extensions are defined in the XML text returned by GetCustomUI. 

	<?xml version="1.0" encoding="utf-8"?>
	<customUI xmlns="http://schemas.microsoft.com/office/2009/07/customui"
		onLoad="onLoadRibbon">
		<ribbon>
			<tabs>
				<tab id="ExplorerTab" label="JOA Tutorial">
					<group id="Group1" label="Happy Group">
						<button id="SmileButton" imageMso="HappyFace" size="large"
							label="Smile" onAction="onSmileButtonClicked" />
						<toggleButton id="JoaTaskPane" imageMso="HappyFace"
							size="large" label="Show/Hide" onAction="onJoaTaskPaneClicked"
							getPressed="onJoaTaskPaneGetPressed" />
						<button id="SmileButton2" getImage="onSmileButton2GetImage"
							size="large" label="Smile" onAction="onSmileButton2Clicked" />
					</group>
				</tab>
			</tabs>
		</ribbon>
	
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
	</customUI>

fff



