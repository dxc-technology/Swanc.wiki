The Fragment widget is a box that can contain other widgets.  It is very versatile and it can be used for many different things including a button, a tab bar etc.

The attributes for the Input widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
clickAction | Function | This is a function that is called when a user taps on the fragment.  The function signature is `function(Fragment Widget, x position of user tap, y position of user tap)`
selectWidget | Widget | If this widget is not null, it allows the fragment to be selected instead on selecting the whole fragment.  When this is selected, this widget is not returned but the fragment.
  
