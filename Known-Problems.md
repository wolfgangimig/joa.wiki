### Wrong Combobox Extent
The select list for a Combobox or ChoiceBox paints the scene background right to and at the bottom of the list, if the style sheet assigns a background image to the style class `.root`:

style.css:

    .root {
        -fx-background-image: url("background.jpg");
    }


![Known problem with  Combobox](https://github.com/wolfgangimig/joa/blob/master/wiki/tutorial/images/Knp_ComboboxExtent.png)


This does not happen, if a new style class is created and explicitly assigned to the pane that is passed in the constructor of `Scene`.

style.css:

    .myroot {
         -fx-background-image: url("background.jpg");
    }

ControllerClass.java:

    GridPane grid = new GridPane();
    grid.getStyleClass().add("myroot");
    Scene scene = new Scene(grid);

