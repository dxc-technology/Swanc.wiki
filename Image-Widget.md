The image widget displays an image to the screen.

An image can be a PNG or JPG file.  It is necessary to see if the image format used can be used on the particular OS.  There are problems displaying JPG images on Windows Phone 8.

The attributes for the Image widget are the following:

Attributes | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main widget class.
imageSrc | String | The filename of the image.
image | Image | This stores the actual image once it has been loaded into memory.
onLoad | Function | This is a callback function that is called once the image has been loaded into memory.  The method signature is `function()`.
clickAction | Function | This is a function that is called when a user taps on the image.  The function signature is `function(Image Widget, x position of user tap, y position of user tap)`



text | String | The actual text to be displayed.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
font | String | This is the font type face like "Arial".  Depending on the OS, this may be ignored and the best fit may be found.
fontType | String | This can be "bold", "italic" and "normal".  "normal" is the default.
textBaseLine | String | This is the baseline for the font can be "hanging", "middle", "top", "alphabetic", "ideographic", "bottom".  The default is "top".
vertical | Boolean | If this is true, the text will be displayed vertically.  If this is fault the text is shown horizontally.  The default is false.
fontsize | Integer | This is the font size of the text.