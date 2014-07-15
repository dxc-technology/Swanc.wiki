Page is a widget that is a rectangle that refers to a single page.  The Page can be the size of the screen, or just the partial size of the screen.

Page is assigned within a PageFlow so it can have page transformations associated to it.

The attributes for the Page widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
previousPage | Page Widget | Stores a link to the previous page, to be used by the page flow.
pageFullyOpen | Boolean | Set to true when the page is full open.
pageFlowController | IPageFlowController | On open page stores the IPageFlowController, so it can be stored.  If this is null, then this is stored at PageFlow level and the page flow is the same for all pages.
partialShownX | Integer | Show partial page x position.
partialShownY | Integer | Show partial page y position.
swipeLeftAction | Function | The function called when a swipe left by the user is detected.  Function signature is `function(page)`.
swipeRightAction | Function | The function called when a swipe right by the user is detected.  Function signature is `function(page)`.
swipeDownAction | Function | The function called when a swipe down by the user is detected.  Function signature is `function(page)`.
swipeUpAction | Function | The function called when a swipe up by the user is detected.  Function signature is  `function(page)`.

The Page widget is used in conjunction with the [PageFlow widget](https://github.com/csc/Swanc/wiki/PageFlow-Widget).  For an example on how to use the PageFlow and Page widget click [HERE.](https://github.com/csc/Swanc/wiki/PageFlow-and-Page)