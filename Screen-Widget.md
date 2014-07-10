The Screen is the root UI widget and contains information about the screen.  All applications only have one Screen widget.  It is the top parent for all the other widgets.
        
To obtain the Screen widget in JavaScript use the function:
        
        ```var screen = mm.App.getScreen();```
        
The screen widget is automatically created when the framework is initialised.

The attributes for the text widget are the following:

Attributes | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main widget class.
originalWidth | Integer | This is the size of the screen the application was initially developed for.  If this is not set to null, all the other widgets will scale to this width.
originalHeight | Integer | This is the size of the screen the application was initially developed for.  If this is not set to null, all the other widgets will scale to this height.
scaleX | Float | The scale currently being used for x.  Only if originalWidth != null.
scaleY | Float | The scale currently being used for y.  Only if originalHeight != null.