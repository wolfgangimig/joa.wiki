The class `MessageBox` provides convenient functions to show message boxes. This function, e.g., opens a message box with a message text and an OK button.

MessageBox.java:

    public static void show(Object owner, 
        String title, 
        String text, 
        AsyncResult<Integer> asyncResult)


Like modal dialogs, message boxes must be associated to an owner window and can only be invoked asynchronously. If the box is closed, the callback expression `asyncResult` is invoked and the ID of the activated button is passed as result parameter.


### Example
This example is based on the [tutorial](Tutorial) project.

* In class `JoaAddin1` replace the function `onHappyButtonClicked` with the following implementation.

JoaAddin1.java:

    public void onHappyButtonClicked(IRibbonControl ribbonControl) {
    	Object owner = getApplication().ActiveWindow();
    	MessageBox.show(owner, "Message", "You pressed the " + ribbonControl.getId(), (result, ex) -> {
    		System.out.println("MessageBox closed by button=" + result);
    	});
    }


* Launch "Tutorial" and start Outlook.
* Click on "HappyButton"

