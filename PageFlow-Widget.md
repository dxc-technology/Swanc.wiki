PageFlow stores the pages that are shown to the user.   It handles the page transformation between pages, and records the navigation so it is possible to use the back button.  Many of the features of PageFlow are controlled here, making page transformation easier for the developer.

The attributes for the PageFlow widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
currentShownPage | [Page](https://github.com/csc/Swanc/wiki/Page-Widget) | This is the page that is currently being shown to the user.  On top of the stack.
pageFlow | Array of [Page](https://github.com/csc/Swanc/wiki/Page-Widget) | Array of Page widget.  
pageFlowController | IPageFlowController | This stores the IPageFlowController, if it is not stored at page level. 

The PageFlow widget is used in conjunction with the [Page widget](https://github.com/csc/Swanc/wiki/Page-Widget).  For an example on how to use the PageFlow and Page widget click [HERE.](https://github.com/csc/Swanc/wiki/PageFlow-and-Page)