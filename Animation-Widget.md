This is a rectangle that can display animations.  The animation might be a simple ticker or scroll, or it could be a 2d game.
        
All the widget being animated, sprites, are contained within this widget.  This is a container widget.  Any other widget can be animated.

The attributes for the Animation widget are:

Attribute | Type | Description
 --- | --- | ---
m | [Widget](https://github.com/csc/Swanc/wiki/Main-Widget-Class) | The main Widget Class.
s | [WidgetStyle](https://github.com/csc/Swanc/wiki/Widget-Style) | The style of the widget.
clickAction | Function | This is a function that is called when a user taps on the fragment.  The function signature is `function(Animation Widget, x position of user tap, y position of user tap)`
animate: animateIn,  // This is a function that is called on each animation loop.  This is for external use.
                playAnimation: false,  // When true the animation is being played, when false the animation is not played.
                animationTimeout: 33,  // This sets the amimation interval, in miliseconds (Integer).  Set as default to 33 miliseconds, standard to trick eye for smooth animation.  This is only a reference, if each screen takes longer than 33 miliseconds to draw than the value will actually be higher.
                s: null,  // Links to WidgetStyle that specifies the style of this animation.  If this is set to null, no background rectangle is drawn.
                clickAction: null,  // Links to WidgetClick, this is called when the animation is clicked/tapped.
                redrawAll: false,  // When true the whole screen is drawn on the animation (not just animation area.)
                animationLoop: null,  // This is called on each animation loop, checks for collisions etc.  (This is generally used only for internal use).
                timeOutRunning: null,  // Stores the animate time out.  (Internal use only)
                collisions: null // CollisionDetection class: Stores the possible collisions within this animation.