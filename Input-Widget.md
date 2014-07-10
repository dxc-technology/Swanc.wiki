The input widget allows the user to enter text into a text field.

The attributes for the Input widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
text | [Text Widget](https://github.com/csc/Swanc/wiki/Text-Widget) | This points to the Text widget this is where the font, fontsize etc for this input widget is defined.
multiline | Boolean | If this is set to true the text is multiline input, otherwise it is single line input.  The default is single line input.
numberCharacterLimit | Integer | If null, no limit exists.  Maximum number of characters that are allowed in the input.
action | Function | Function that is called when the user taps enter.  The signature for this function is `function(Input Widget, Text Value Entered)`
scrollLeftRight | Boolean | If this is set to true it is possible for the user to scroll the text left and right.  The default is false.
scrollUpDown | Boolean | If this is set to true it is possible for the user to scroll the text up and down.  The default is true.
maxWidth | Integer | If scrollLeftRight equals true, then it is possible to set the maximum width.  The default is m.w.
