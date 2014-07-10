The input widget allows the user to enter text into a text field.

The attributes for the Input widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
text | [Text Widget](https://github.com/csc/Swanc/wiki/Text-Widget) | This points to the Text widget this is where the font, fontsize etc for this input widget is defined.
multiline | Boolean | If this is set to true the text is multiline input, otherwise it is single line input.  The default is single line input.
numberCharacterLimit | Integer | If null, no limit exists.  Maximum number of characters that are allowed in the input.