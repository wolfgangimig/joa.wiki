The example [FolderHomePage](https://github.com/wolfgangimig/joa/tree/master/java/examples/FolderHomePage) is a proof of concept for creating custom folder views.

![FolderView](https://github.com/wolfgangimig/joa/blob/master/wiki/tutorial/images/FolderView.png)

## MSDN article

The MSDN article [Outlook Customization for Integrating with Enterprise Applications](http://msdn.microsoft.com/en-us/library/aa479345.aspx) shows in section "Hosting Managed Controls in Outlook Folder Home Pages" how to create a custom folder view that replaces the list of items displayed by the Outlook explorer. 


One has to wrap the view into an ActiveX object and create an HTML page that loads it. The HTML page is assigned as the "home page" of the folder. The ActiveX object can be initialized in JavaScript code on the HTML page. The Outlook application is available and can be passed to the ActiveX e.g. in the body-onLoad event. 


Since the HTML browser creates the ActiveX object via COM, all communication between the ActiveX and the Add-in has to be routed through their COM interfaces. Hence, it can be complicated to share data between them.


## JOA Solution
With JOA, a custom folder view works basically similar to the MSDN example: an HTML page that loads an ActiveX has to be assigned as the folder's "home page". But the ActiveX is the same for all folder views and is already included in JOA's native library. The view object is just embedded as a child window into the ActiveX. Since it is instantiated inside the Add-in code, it can easily access the internal data model. It is not required to communicate via COM interfaces.