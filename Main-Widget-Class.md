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

