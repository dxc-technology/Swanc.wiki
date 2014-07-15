# Improvements

A list of improvements are provided, these are not listed by preference.

* To add a widget plugin structure.  This will enabled new widgets to be designed in separate JavaScript files an example might be a new Grid Widget.  A Javascript file called "grid_widget.js" could be developed.  It will then be possible for the main API "mm.js" to pick up this new widget so that it can be added to Swanc with no code changes to "mm.js".  Having a widget plugin structure will enable other developers to quickly develop new widgets that can be shared.

* Use JSON files instead on XML files for the configuration.  This should allow for quicker loading and also will remove the need for jQuery.

* It is necessary to check then when a page completely covers another page, that the page under is not drawn to improve performance in certain circumstances.

* Provide more examples and improve the Kitchen Sink.