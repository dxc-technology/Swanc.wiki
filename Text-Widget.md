The text widget displays text.

The attributes for the text widget are the following:

Attributes | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main widget class.
text | String | The actual text to be displayed.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
font | String | This is the font type face like "Arial".  Depending on the OS, this may be ignored and the best fit may be found.
fontType | String | This can be "bold", "italic" and "normal".  "normal" is the default.
textBaseLine | String | This is the baseline for the font can be "hanging", "middle", "top", "alphabetic", "ideographic", "bottom".  The default is "top".
vertical | Boolean | If this is true, the text will be displayed vertically.  If this is fault the text is shown horizontally.  The default is false.
fontsize | Integer | This is the font size of the text.
