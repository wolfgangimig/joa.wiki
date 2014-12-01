This page is inspired from the [homonymous MSDN article](http://msdn.microsoft.com/en-us/library/vstudio/bb608590(v=vs.110).aspx). The visibility state of a task pane should be synchronized with a toggle-button on the ribbon bar. The solution looks completely different from the MSDN code, because JOA does not provide an object like `Globals.Ribbons`. Although, it is easy to achieve.

### Example
This example is based on the [tutorial](Tutorial) where the task pane `ExplorerTaskPane` and a corresponding ribbon button (with ID `JoaTaskPane`) is defined. Following the tutorial, the ribbon button is already able to show and hide the task pane by its handler function:

Ribbon.Microsoft.Outlook.Explorer.xml:

	<toggleButton id="JoaTaskPane" ... 
		onAction="onJoaTaskPaneClicked" />

JoaAddin1.java:

    public void onJoaTaskPaneClicked(Dispatch control, Boolean pressed) {
        BackgTask.run(() -> {
            if (taskPane.hasWindow()) {
                taskPane.setVisible(pressed); // show or hide task pane
            } else {
                ... create task pane
            }
        });
    }


The toggle button's state is already synchronized with the visibility of the task pane, as far as the task pane is not closed by the close button next to the caption. But if the task pane is closed by this button, the ribbon button is not updated. Walk through the following steps to make this work.

* In the ribbon XML definition, add an attribute `onLoad` to the tag `customUI` and specify a handler function name, e.g. `onRibbonLoad`. The Add-in will receive an `IRibbonUI` object by this function.
* Furthermore, add an attribute `getPressed` to the toggle button definition and assign a handler function name. The ribbon control will call this function to obtain the checked-state of the button.

Ribbon.Microsoft.Outlook.Explorer.xml:

    <customUI ... onLoad="onLoadRibbon">
        ...
        <ribbon>
            ...
                <toggleButton id="JoaTaskPane" ...
                    onAction="onJoaTaskPaneClicked" 
                    getPressed="onJoaTaskPaneGetPressed"/>
            ...

* Define a member of type `IRibbonUI` to store a reference to the ribbon object. Because it must be accessible from the task pane object, add a getter function for this member.
* Define the handler function `onLoadRibbon` and assign the passed ribbon object to the member variable.
* Define the handler function `onJoaTaskPaneGetPressed` in the Add-in class. Return the visibility state of the task pane.

JoaAddin1.java:

    public class JoaAddin1 extends OutlookAddin {
        ...
        private IRibbonUI ribbon;
        ...
        public IRibbonUI getRibbon() {
            return ribbon;
        }
        ...
        public void onLoadRibbon(IRibbonUI ribbon) {
            this.ribbon = ribbon;
        }
        ...
        public boolean onJoaTaskPaneGetPressed(IRibbonControl control) {
            boolean ret = taskPane.isVisible();
            return ret; 
        }


* Override the event handler `onVisibilityStateChanged` in the task pane class. Notify the ribbon bar, that the toggle button has to be refreshed.

ExplorerTaskPane.java:

	@Override
	public void onVisibleStateChange(_CustomTaskPane ctp) throws ComException {
		Globals.getThisAddin().getRibbon().InvalidateControl("JoaTaskPane");
	}







