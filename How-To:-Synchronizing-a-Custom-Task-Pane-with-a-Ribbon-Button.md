This page is inspired from the [homonymous MSDN article](http://msdn.microsoft.com/en-us/library/vstudio/bb608590(v=vs.110).aspx). The visibility state of a task pane should be synchronized with a ribbon toggle-button. The solution looks completely different from the MSDN code, because JOA does not provide an object like `Globals.Ribbons`. Although, it is easy to achieve.

### Example
This example is based on the [tutorial](Tutorial) where the task pane `ExplorerTaskPane` and a corresponding ribbon button (with ID `JoaTaskPane`) is defined. Following the tutorial, the ribbon button is already able to show and hide the task pane by its handler function:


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


Furthermore, the state of the button is already 






