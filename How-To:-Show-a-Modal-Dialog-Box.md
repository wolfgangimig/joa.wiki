A modal dialog stays always on top of the Outlook explorer or inspector window. The user has to close the dialog before she can continue working with Outlook.

### Basically...
... showing a modal dialog is as easy as this:


        Dialog1 dialog = new Dialog1();
        _Explorer owner = Globals.getThisAddin().getApplication().ActiveExplorer();

        dialog.showAsync(owner, (result, ex) -> {
            // ... process result or exception
        });


Whereby `Dialog1` is a class derived from `ModalDialogFX`. It has to implement the function `createScene`, which builds the JavaFX scene object.

Showing the dialog has to be an asynchronous task, otherwise Outlook would be blocked from processing any messages, including those that were sent to access its object model. 

An owner window has to be passed. The modal dialog sits always on top of this window and blocks its user interface. Explorer and Inspector windows can be passed as owner. Another modal dialog object can be a valid owner too. 



### Example
This example is based on the [tutorial](Tutorial) project. The custom task pane is extended to open a modal dialog box.

![Modal Dialog](https://github.com/wolfgangimig/joa/blob/master/wiki/tutorial/images/ModalDialog.png)

* Create a new class `Dialog1` in package `addin1`. 
* Extend the class from `ModalDialog<String>`
* (Press Ctrl-Shift-O to add the required package imports)
* Add a constructor that sets the dialog's title.

Dialog1.java:

    public class Dialog1 extends ModalDialogFX<String> {

        public Dialog1() {
            setTitle("Tutorial Dialog");
        }
    }


* Define the function `createScene` that builds the dialog's view.

Dialog1.java:

	@Override
	protected Scene createScene() throws ComException {
		
		GridPane grid = new GridPane();
		grid.setAlignment(Pos.CENTER);
		grid.setHgap(10);
		grid.setVgap(10);
		grid.setPadding(new Insets(10));

		Text text = new Text("Enter some text and click a button.");
		grid.add(text, 0, 0, 2, 1);
		
		final TextField textField = new TextField();
		grid.add(textField, 0, 1, 2, 1);

		Button bnOK = new Button("OK");
		grid.add(bnOK, 0, 2);
		Button bnCancel = new Button("Cancel");
		grid.add(bnCancel, 1, 2);
		
		bnOK.setOnAction((e)-> {
			Dialog1.this.finish(textField.getText());
		});

		bnCancel.setOnAction((e)-> {
			Dialog1.this.finish("");
		});
		
		Scene dialog = new Scene(grid);
		return dialog;
	}



_Hint: `Dialog1.this.finish()` will invoke the callback expression passed to `dialog.showAsync()`._


* Replace the `createScene` function in class ExplorerTaskPane by this one:

ExplorerTaskPane.java:

	@Override
	protected Scene createScene() throws ComException {
		GridPane grid = new GridPane();
		grid.setHgap(10);
		grid.setVgap(10);
		grid.setPadding(new Insets(10));
		
		int row = 0;
		
		Button btn = new Button("Show Dialog");
		grid.add(btn, 0, row++);
		
		Label userName = new Label("Received text:");
		grid.add(userName, 0, row++, 2, 1);
		
		final TextField userTextField = new TextField();
		grid.add(userTextField, 0, row++, 2, 1);

		Scene scene = new Scene(grid);

		btn.setOnAction((event) -> {
			
			Dialog1 dialog = new Dialog1();
			_Explorer owner = Globals.getThisAddin().getApplication().ActiveExplorer();
			
			dialog.showAsync(owner, (result, ex) -> {
				if (result.length() != 0) {
					userTextField.setText(result);
				}
			});

		});
		
		return scene;
	}

* Launch "Tutorial" and start Outlook.
* Show task pane
* Click button "Show Dialog"
* Enter some text and click "OK"
* The text should be inserted into the text field in the task pane
