The "HappyFace" icon is among several others provided by Microsoft Office (see [2007 Office System Add-In: Icons Gallery](http://www.microsoft.com/en-us/download/details.aspx?id=11675)). But how can we use our own images? 

To achieve this, a `getImage` callback function has to be implemented in the Add-in class.

### Example
This page describes how to display a custom icon in the ribbon bar. It is based on the classes defined in the [tutorial](Tutorial) example.

![Custom Button Image](https://github.com/wolfgangimig/joa/blob/master/wiki/tutorial/images/CustomButtonImage.png)

* Copy the icon [MyHappyFaceIcon.png](https://github.com/wolfgangimig/joa/blob/master/wiki/tutorial/images/MyHappyFaceIcon.png) into the `addin1` package of the source folder "res".
* Add a new member of type `java.util.Map` and initialize it in the constructor as follows:

JoaAddin1.java:

    final Map<String, Dispatch> ribbonIcons;

    public JoaAddin1() {
        Globals.setThisAddin(this);
        ribbonIcons = createRibbonIconsFromResources(this.getClass(), new String[] { "MyHappyFaceIcon.png" });
    }


* Add a button definition in the Ribbon as follows:

Ribbon.Microsoft.Outlook.Explorer.xml:

    ...
        <button id="HappyButton2" getImage="onHappyButton2GetImage" size="large"
             label="Smile" />
    </group>

* The button definition defines a `getImage` callback named `onHappyButton2GetImage`. Implement a handler function that returns the image.

JoaAddin1.java:

    public Dispatch onHappyButton2GetImage(IRibbonControl control) {
        Dispatch picdisp = ribbonIcons.get("MyHappyFaceIcon.png");
        return picdisp;
    }

* Save all changes, start the Add-in and start Outlook

