Showing a **non-modal** dialog is archived the same way as in any ordinary JavaFX application:

	private void showDialog() {
		
		GridPane grid = new GridPane();
		grid.setAlignment(Pos.CENTER);
		grid.setHgap(10);
		grid.setVgap(10);
		grid.setPadding(new Insets(10));
		
		Text text = new Text("Enter some text and click a button.");
		grid.add(text, 0, 0);
		
		final TextField textField = new TextField();
		grid.add(textField, 0, 1);

		Button bnOK = new Button("OK");
		grid.add(bnOK, 0, 2);
		
		Scene dialog = new Scene(grid);
		
		Stage stage = new Stage();
		stage.setScene(dialog);
		
		bnOK.setOnAction((e)-> {
			stage.close();
		});

		stage.show();
		
		stage.toFront();
	}
