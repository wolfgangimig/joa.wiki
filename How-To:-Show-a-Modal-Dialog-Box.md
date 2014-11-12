A modal dialog stays always on top of the Outlook explorer or inspector window. The user has to close the dialog before she can continue working with Outlook.

### Example
This example is based on the [tutorial](Tutorial) project.

* Create a new class `Dialog1` in package `addin1`. 
* Extend the class from `ModalDialog<String>`
* (Press Ctrl-Shift-O to add the required package imports)
* Add a constructor that sets the dialog title.

Dialog1.java:

    public class Dialog1 extends ModalDialog<String> {

        public Dialog1() {
            setTitle("Tutorial Dialog");
        }
    }

