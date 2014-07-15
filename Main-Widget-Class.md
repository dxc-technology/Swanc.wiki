All of the Widgets inherit from the Widget Class.  In JavaScript inheritance does not exist as we know it in Java, so instead of inheritance association has been used.

Every widget has an attribute called "m".  "m" points to the widget class.  The widget class holds the common attributes.

For example one of the attributes in the widget class is "hidden".  When "hidden" is set to true, the widget is not shown to the user.  In JavaScript to set "hidden" to true it is necessary to include the "m" attribute.  So the code will be:
```
myWidget.m.hidden = true;
```
However in the XML, it is not necessary to refer to the "m" attribute.  The attribute can be written directly in the widget as:
```
<Widget>
	<Id>myWidget</Id>
        <Hidden>True</Hidden>
</Widget>
```

The attributes that are available in the Widget Class are:

Attribute | Type | Description
 --- | --- | ---
id | String | This is the ID of the Widget.
type | String | This is the type of the widget.  This is so a developer can associate any type to the widget and this can help group the widgets.  This is used a lot in drop and drag and animations.
className | String | This is the class name of the widget and it should not be changed.
parent | Widget | This points to the parent widget of this widget.  The only Widget that has a parent set to null is the Screen widget. 
x | String | This is the x position of this widget within its parent.  It can be a pixel value or a percentage.  A pixel value is written as "10" and a percentage as "40%".
y | String | This is the y position of this widget within its parent.  It can be a pixel value or a percentage.  A pixel value is written as "10" and a percentage as "40%".
w | String | This is the width of the widget within its parent.  It can be a pixel value or a percentage.  A pixel value is written as "100" and a percentage as "50%".
h | String | This is the height of the widget within its parent. It can be a pixel value or a percentage.  A pixel value is written as "100" and a percentage as "50%".
l | Integer | This is the layer of this widget within its parent.  A widget with a higher layer number is drawn over a widget with a lower layer number.
