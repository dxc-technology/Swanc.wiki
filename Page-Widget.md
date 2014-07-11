Page is widget that is a rectangle that refers to a single page.  The Page can be the size of the screen, or just the partial size of the screen.

Page is assigned within a PageFlow so it can have page transformations associated to it.

The attributes for the Page widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
shownX: 0,  // Internal use, to store page shown x position.
                shownY: 0,  // Internal use, to store page shown y position.
                fullPageX: null,  // Internal use.
                fullPageY: null,  // Internal use.
                previousPage: null,  // Stores a link to the previous page, to be used by the page flow.
                pageFullyOpen: false,  // Set to true when the page is full open.
                transparency: -1,  // Sets the transparency, used for fade in and fade out.  255 is max transparency.
                pageFlowController: null,  // On open page stores the IPageFlowController, so it can be stored.  If this is null, then this is stored at PageFlow level and the page flow is the same for all pages.
                partialShownX: null,  // Show partial page x position.
                partialShownY: null,  // Show partial page y position.
                partialNowShown: false,  // Internal use only.
                swipeLeftAction: null,  // function called when a swipe left by the user is detected.  (Signature: function(page))
                swipeRightAction: null,  // function called when a swipe right by the user is detected.  (Signature: function(page))
                swipeDownAction: null,  // function called when a swipe down by the user is detected.  (Signature: function(page))
                swipeUpAction: null  // function called when a swipe up by the user is detected.  (Signature: function(page))